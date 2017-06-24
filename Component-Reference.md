# DAYLIGHT

Defines a daylight savings time range within a VTIMEZONE component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-62">RFC 5545 p.62-71</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/DaylightSavingsTime.html"><code>DaylightSavingsTime</code></a>

</td></tr>
</table>

**Examples:**

```java
VTimezone timezone = new VTimezone("Eastern Standard Time");
DaylightSavingsTime daylight = new DaylightSavingsTime();
Date start = ...
daylight.setDateStart(start);
daylight.setTimezoneOffsetFrom(-5, 0);
daylight.setTimezoneOffsetTo(-4, 0);
timezone.addDaylightSavingsTime(daylight);
```


---

# STANDARD

Defines a standard time range within a VTIMEZONE component.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-62">RFC 5545 p.62-71</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/StandardTime.html"><code>StandardTime</code></a>

</td></tr>
</table>

**Examples:**

```java
VTimezone timezone = new VTimezone("Eastern Standard Time");
StandardTime standard = new StandardTime();
Date start = ...
standard.setDateStart(start);
standard.setTimezoneOffsetFrom(-4, 0);
standard.setTimezoneOffsetTo(-5, 0);
timezone.addStandardTime(standard);
```

---

# VALARM

Defines a reminder for an event or to-do task. This class contains static factory methods to aid in the construction of valid alarms.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-71">RFC 5545 p.71-6</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/VAlarm.html"><code>VAlarm</code></a>

</td></tr>
</table>

**Examples:**

```java
//audio alarm
Trigger trigger = ...
Attachment sound = ...
VAlarm audio = VAlarm.audio(trigger, sound);

//display alarm
Trigger trigger = ...
String message = "Meeting at 1pm";
VAlarm display = VAlarm.display(trigger, message);

//email alarm
Trigger trigger = ...
String subject = "Reminder: Meeting at 1pm";
String body = "Team,\n\nThe team meeting scheduled for 1pm is about to start.  Snacks will be served!\n\nThanks,\nJohn";
List<String> to = Arrays.asList("janedoe@example.com", "bobsmith@example.com");
VAlarm email = VAlarm.email(trigger, subject, body, to);
```

---

# VEVENT

Defines a scheduled activity, such as a meeting that's two hours long.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-52">RFC 5545 p.52-5</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/VEvent.html"><code>VEvent</code></a>

</td></tr>
</table>

**Examples:**

```java
VEvent event = new VEvent();
Date start = ...
event.setDateStart(start);
Date end = ...
event.setDateEnd(end);
event.setSummary("Team Meeting");
event.setLocation("Room 21C");
event.setCreated(new Date());
event.setRecurrenceRule(new RecurrenceRule(Frequency.WEEKLY));
```

---

# VFREEBUSY

Defines a collection of time ranges that describe when the person is available or unavailable.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-59">RFC 5545 p.59-62</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/VFreeBusy.html"><code>VFreeBusy</code></a>

</td></tr>
</table>

**Examples:**

```java
VFreeBusy freebusy = new VFreeBusy();

FreeBusy fb = new FreeBusy();
fb.setType(FreeBusyType.BUSY);

Date onePM = ...
Date threePM = ...
fb.addValue(onePM, threePM);

Date fourPM = ...
Duration oneHour = new Duration.Builder().hours(1).build();
fb.addValue(fourPM, oneHour);

freebusy.addFreeBusy(fb);
```

---

# VJOURNAL

Defines descriptive text associated with the calendar data.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-57">RFC 5545 p.57-9</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/VJournal.html"><code>VJournal</code></a>

</td></tr>
</table>

**Examples:**

```java
VJournal journal = new VJournal();
journal.setSummary("Team Meeting");
journal.setDescription("The following items were discussed: ...");
byte[] slides = ...
journal.addAttachment(new Attachment("application/vnd.ms-powerpoint", slides));
```

---

# VTIMEZONE

Defines a timezone's UTC offsets throughout the year.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-62">RFC 5545 p.62-71</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/VTimezone.html"><code>VTimezone</code></a>

</td></tr>
</table>

**Examples:**

```java
VTimezone timezone = new VTimezone("Eastern Standard Time");

StandardTime standard = new StandardTime();
Date startStandard = ...
standard.setDateStart(startStandard);
standard.setTimezoneOffsetFrom(-4, 0);
standard.setTimezoneOffsetTo(-5, 0);
timezone.addStandardTime(standard);

DaylightSavingsTime daylight = new DaylightSavingsTime();
Date startDaylight = ...
daylight.setDateStart(startDaylight);
daylight.setTimezoneOffsetFrom(-5, 0);
daylight.setTimezoneOffsetTo(-4, 0);
timezone.addDaylightSavingsTime(daylight);
```

---

# VTODO

Defines a task or assignment.

<table>
<tr><td width="100"><b>Definition:</b></td><td>

<a href="http://tools.ietf.org/html/rfc5545#page-55">RFC 5545 p.55-7</a>

</td></tr>
<tr><td width="100"><b>Java class:</b></td><td>

<a href="http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/component/VTodo.html"><code>VTodo</code></a>

</td></tr>
</table>

**Examples:**

```java
VTodo todo = new VTodo();
todo.setSummary("Complete report");
Date due = ...
todo.setDateDue(due);
todo.setStatus(Status.confirmed());
```