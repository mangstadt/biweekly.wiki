iCalendar data can be encoded in XML.  This format is called **xCal**.  The xCal specification is defined in [RFC 6321](http://tools.ietf.org/html/rfc6321).

Below is an example of an xCal document.

```xml
<?xml version="1.0" encoding="utf-8"?>
<icalendar xmlns="urn:ietf:params:xml:ns:icalendar-2.0">
  <vcalendar>
    <properties>
      <version>
        <text>2.0</text>
      </version>
      <prodid>
        <text>-//Microsoft Corporation//Outlook 14.0 MIMEDIR//EN</text>
      </prodid>
    </properties>
    <components>
      <vevent>
        <properties>
          <uid>
            <text>d6d88f2e50080b9602da53dac1102762</text>
          </uid>
          <dtstamp>
            <date-time>2013-06-01T08:00:00Z</date-time>
          </dtstamp>
          <summary>
            <parameters>
              <language>
                <text>en-us</text>
              </language>
            </parameters>
            <text>Team Meeting</text>
          </summary>
          <dtstart>
            <date-time>2013-06-10T12:00:00Z</date-time>
          </dtstart>
          <duration>
            <duration>PT1H</duration>
          </duration>
          <rrule>
            <recur>
              <freq>WEEKLY</freq>
              <interval>2</interval>
            </recur>
          </rrule>
        </properties>
      </vevent>
    </components>
  </vcalendar>
</icalendar>
```

# 1 Reading XML-encoded iCalendar data

## 1.1 [`XCalReader`][1]

The [`XCalReader`][1] class handles the parsing of XML-encoded iCalendar data.  The data is read in a **streaming** fashion, meaning it parses the data as it is read off the wire.  This results in a smaller memory footprint than other approaches.

[`XCalReader`][1] automatically takes timezone data into account by parsing date/time values according to their assigned VTIMEZONE definition.  See the [[Timezones]] page for more information on working with timezones.

### 1.1.1 Important methods

**[`readNext()`][2]**  
Parses and returns the next [`ICalendar`][9] object in the data stream.  The method returns `null` when the end of stream has been reached.

**[`getWarnings()`][3]**  
Returns any problems the parser encountered while parsing the [`ICalendar`][9] object that was last returned by [`readNext()`][2].  Examples of things that could cause warnings are:  unparseable property values (such as malformed date values).

**[`close()`][4]**  
As with all I/O operations, it's important to call the [`close()`][4] method when you are done with the [`XCalReader`][1] object in order to properly close the input stream.

Please see the [Javadocs] for a complete listing of all the methods.

### 1.1.2 Example

The example below outputs the start times and summaries of each event in an XML-encoded iCalendar data stream.

Note that, when outputting the start dates, the `DateFormat` object is not configured with a timezone.  Therefore, the dates will be *displayed* in the user's local timezone.  For example, if a date/time value has a time of 13:00 UTC, and the user's local timezone is 5 hours behind UTC, the time will be displayed as "08:00".

```java
File file = new File("events.xml");
XCalReader reader = new XCalReader(file);
try {
  ICalendar ical;
  DateFormat df = new SimpleDateFormat("MM/dd/yyyy HH:mm");
  while ((ical = reader.readNext()) != null) {
    for (VEvent event : ical.getEvents()) {
      DateStart dateStart = event.getDateStart();
      String dateStartStr = (dateStart == null) ? null : df.format(dateStart.getValue());

      Summary summary = event.getSummary();
      String summaryStr = (summary == null) ? null : summary.getValue();

      if (summaryStr != null && dateStartStr != null) {
        System.out.println(dateStartStr + ": " + summaryStr);
        continue;
      }

      if (summaryStr != null){
        System.out.println(summaryStr);
        continue;
      }

      if (dateStartStr != null){
        System.out.println(dateStartStr);
        continue;
      }
    }
  }
} finally {
  reader.close();
}
```

## 1.2 [`XCalDocument`][12]

Alternatively, the [`XCalDocument`][12] class can be used to read XML-encoded iCalendar data.  This class is essentially a wrapper for a [`org.w3c.dom.Document`][Document] object, providing methods that read and write [`ICalendar`][9] objects from/to the DOM tree.

### 1.2.1 Important methods

**[`getICalendars()`][10]**  
Parses all [`ICalendar`][9] objects that exist inside of the DOM tree.

**[`getDocument()`][11]**  
Returns the wrapped [`Document`][Document] object, giving you full control over the XML data.

Please see the [Javadocs] for a complete listing of all the methods.

### 1.2.2 Example

The example below reads XML-encoded iCalendar data from the Internet and outputs the start times and summaries of each event.

```java
InputStream in = new URL("http://example.com/events.xml").openStream();
XCalDocument document;
try {
  document = new XCalDocument(in);
} finally {
  in.close();
}

List<ICalendar> icals = document.getICalendars();
DateFormat df = new SimpleDateFormat("MM/dd/yyyy HH:mm");
for (ICalendar ical : icals){
  for (VEvent event : ical.getEvents()) {
    DateStart dateStart = event.getDateStart();
    String dateStartStr = (dateStart == null) ? null : df.format(dateStart.getValue());

    Summary summary = event.getSummary();
    String summaryStr = (summary == null) ? null : summary.getValue();

    if (summaryStr != null && dateStartStr != null) {
      System.out.println(dateStartStr + ": " + summaryStr);
      continue;
    }

    if (summaryStr != null){
      System.out.println(summaryStr);
      continue;
    }

    if (dateStartStr != null){
      System.out.println(dateStartStr);
      continue;
    }
  }
}
```

## 1.3 A note about unparseable property values

If a property's value cannot be parsed, or if the property's XML element does not have the correct child elements, the property is parsed as an [`Xml`] property and a warning is logged.  [`Xml`] properties store the raw XML of the property that could not be parsed.  The code below demonstrates this:

```java
String xml =
"<icalendar xmlns=\"urn:ietf:params:xml:ns:icalendar-2.0\">" +
  "<vcalendar>" +
    "<properties>" +
      "<version>" +
        "<text>2.0</text>" +
      "</version>" +
    "</properties>" +
    "<components>" +
      "<vevent>" +
        "<properties>" +
          "<summary>" +
            "<text>Party at my place.</text>" +
          "</summary>" +
          "<dtstart>" +
            "<date-time>Come over whenever, dude.</date-time>" +
          "</dtstart>" +
        "</properties>" +
      "</vevent>" +
    "</components>" +
  "</vcalendar>" +
"</icalendar>";

XCalReader reader = new XCalReader(xml);
ICalendar ical = reader.readNext();

List<String> warnings = reader.getWarnings();
System.out.println("Warnings: " + warnings);

VEvent event = ical.getEvents().get(0);
System.out.println("DTSTART property: " + event.getDateStart());

Xml prop = event.getProperties(Xml.class).get(0);
System.out.println("XML property: " + XmlUtils.toString(prop.getValue()));

reader.close();
```

The above code produces the following output:

```
Warnings: [dtstart property: (16) Property could not be unmarshalled.  Unmarshalling as an XML property instead.  Reason: (17) Could not parse date-time value.]
DTSTART property: null
XML property: <?xml version="1.0" encoding="UTF-8"?><dtstart xmlns="urn:ietf:params:xml:ns:icalendar-2.0"><date-time>Come over whenever, dude.</date-time></dtstart>
```

# 2 Writing XML-encoded iCalendar data

## 2.1 [`XCalWriter`][5]

The [`XCalWriter`][5] class handles the creation of XML-encoded iCalendar data.

By default, [`XCalWriter`][5] automatically formats all date/time values in UTC time, but this can be changed.  See the [[Timezones]] page for more information on working with timezones.

### 2.1.1 Important methods

**[`write()`][7]**  
Writes the contents of an [`ICalendar`][9] object to the data stream.

**[`close()`][8]**  
As with all I/O operations, it's important to call the [`close()`][8] method when you are done with the [`XCalWriter`][5] object in order to properly close the output stream.  It's especially important for [`XCalWriter`][5] because it must write the proper XML closing tags to properly close the XML document.

Please see the [Javadocs] for a complete listing of all the methods.

### 2.1.2 Example

The example below writes a list of [`ICalendar`][9] objects to an XML file.  The output will be pretty-printed, using an indentation string of 2 spaces.

```java
List<ICalendar> icals = ...
File file = new File("events.xml");
XCalWriter writer = new XCalWriter(file, 2);
try {
  for (ICalendar ical : icals) {
    writer.write(ical);
  }
} finally {
  writer.close();
}
```

## 2.2 [`XCalDocument`][12]

Alternatively, the [`XCalDocument`][12] class can be used to write XML-encoded iCalendar data.  This class is essentially a wrapper for a [`org.w3c.dom.Document`][Document] object, providing methods that read and write [`ICalendar`][9] objects from/to the DOM tree.

### 2.2.1 Important methods

**[`add()`][13]**  
Adds the contents of an [`ICalendar`][9] object to the XML DOM tree.

**[`getDocument()`][11]**  
Returns the wrapped [`Document`][Document] object, giving you full control over the XML data.

**[`write()`][14]**  
Outputs the XML DOM tree to a string or output stream.  This method is overloaded to allow you to customize the write process (for example, by specifying the number of indentation spaces to use to pretty-print the XML).

Please see the [Javadocs] for a complete listing of all the methods.

### 2.2.2 Example

The example below writes a list of [`ICalendar`][9] objects to an XML file.  The output will be pretty-printed, using an indentation string of 2 spaces.

```java
List<ICalendar> icals = ...
XCalDocument document = new XCalDocument();
for (ICalendar ical : icals) {
  document.add(ical);
}

File file = new File("events.xml");
document.write(file, 2);
```

[1]: http://mangstadt.github.io/biweekly/javadocs/latest/index.html?biweekly/io/xml/XCalReader.html
[2]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/StreamReader.html#readNext()
[3]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/StreamReader.html#getWarnings()
[4]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/xml/XCalReader.html#close()
[5]: http://mangstadt.github.io/biweekly/javadocs/latest/index.html?biweekly/io/xml/XCalWriter.html
[7]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/StreamWriter.html#write(biweekly.ICalendar)
[8]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/xml/XCalWriter.html#close()
[9]: http://mangstadt.github.io/biweekly/javadocs/latest/index.html?biweekly/ICalendar.html
[10]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/xml/XCalDocument.html#getICalendars()
[11]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/xml/XCalDocument.html#getDocument()
[12]: http://mangstadt.github.io/biweekly/javadocs/latest/index.html?biweekly/io/xml/XCalDocument.html
[13]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/xml/XCalDocument.html#add(biweekly.ICalendar)
[14]: http://mangstadt.github.io/biweekly/javadocs/latest/biweekly/io/xml/XCalDocument.html#write()
[Document]: http://docs.oracle.com/javase/1.5.0/docs/api/index.html?org/w3c/dom/Document.html
[`Xml`]: http://mangstadt.github.io/biweekly/javadocs/latest/index.html?biweekly/property/Xml.html
[Javadocs]: http://mangstadt.github.io/biweekly/javadocs/latest/index.html