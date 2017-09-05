# CalDAV
In the CalDAV data model, every iCalendar VEVENT, VJOURNAL, VTODO and VFREEBUSY component is stored as an individual HTTP/WebDAV resource.[1](#1)


## Index
1. [Components](#components)
    * [VEVENT](#vevent)
    * [VTODO](#vtodo)
    * [VJOURNAL](#vjournal)
    * [VFREEBUSY](#vfreebusy)
2. [Descriptive Component Properties](#descriptive)
    * [Access classification: CLASS](#class)
    * [Intended venue for the activity: LOCATION](#location)
3. [Date and Time Component Properties](#datetime)
    * [Time Transparency: TRANSP](#transp)
    * [Free/Busy Time: FREEBUSY](#freebusy)

## <a name="components"></a>Components

### <a name="vevent"></a>VEVENT

Provide a grouping of component properties that describe an event.[2](#2)

#### Description

A "VEVENT" calendar component is a grouping of component properties, and possibly including "VALARM" calendar components, that represents a **scheduled amount of time on a calendar**. For example, it can be an activity; such as a one-hour long, department meeting from 8:00 AM to 9:00 AM, tomorrow. Generally, an event will take up time on an individual calendar. Hence, the event will appear as an **opaque interval in a search for busy time**. Alternately, the event can have its Time Transparency set to "TRANSPARENT" in order to prevent blocking of the event in searches for busy time.

The "VEVENT" is **also the calendar component used to specify** an anniversary or daily **reminder** within a calendar. These events have a DATE value type for the "DTSTART" property instead of the default data type of DATE-TIME. If such a "VEVENT" has a "DTEND" property, it MUST be specified as a DATE value also. The anniversary type of "VEVENT" can span more than one date (i.e, "DTEND" property value is set to a calendar date after the "DTSTART" property value).

The "DTSTART" property for a "VEVENT" specifies the inclusive start of the event. For recurring events, it also specifies the very first instance in the recurrence set. The "DTEND" property for a "VEVENT" calendar component specifies the non-inclusive end of the event. For cases where a "VEVENT" calendar component specifies a "DTSTART" property
with a DATE data type but no "DTEND" property, the events non-inclusive end is the end of the calendar date specified by the "DTSTART" property. For cases where a "VEVENT" calendar component specifies a "DTSTART" property with a DATE-TIME data type but no "DTEND" property, the event ends on the same calendar date and time of day specified by the "DTSTART" property. The "VEVENT" calendar component cannot be nested within another calendar component. However, "VEVENT" calendar components can be related to each other or to a "VTODO" or to a "VJOURNAL" calendar
component with the "RELATED-TO" property.

[RFC 2445 - Event](https://tools.ietf.org/html/rfc2445#section-4.6.1)

The following are optional, but MUST NOT occur more than once

class / created / description / dtstart / geo / last-mod / location / organizer / priority / dtstamp / seq / status / summary / transp / uid / url / recurid /

Either 'dtend' or 'duration' may appear in a 'eventprop', but 'dtend' and 'duration' MUST NOT occur in the same 'eventprop'

dtend / duration /

The following are optional, and MAY occur more than once

attach / attendee / categories / comment / contact / exdate / exrule / rstatus / related / resources / rdate / rrule / x-prop

#### Examples

The following is an example of the "VEVENT" calendar component used to represent a meeting that will also be opaque to searches for busy time:

    BEGIN:VEVENT
    UID:19970901T130000Z-123401@host.com
    DTSTAMP:19970901T1300Z
    DTSTART:19970903T163000Z
    DTEND:19970903T190000Z
    SUMMARY:Annual Employee Review
    CLASS:PRIVATE
    CATEGORIES:BUSINESS,HUMAN RESOURCES
    END:VEVENT

The following is an example of the "VEVENT" calendar component used to represent a reminder that will not be opaque, but rather transparent, to searches for busy time:

    BEGIN:VEVENT
    UID:19970901T130000Z-123402@host.com
    DTSTAMP:19970901T1300Z
    DTSTART:19970401T163000Z
    DTEND:19970402T010000Z
    SUMMARY:Laurel is in sensitivity awareness class.
    CLASS:PUBLIC
    CATEGORIES:BUSINESS,HUMAN RESOURCES
    TRANSP:TRANSPARENT
    END:VEVENT


The following is an example of the "VEVENT" calendar component used to represent an anniversary that will occur annually. Since it takes up no time, it will not appear as opaque in a search for busy time; no matter what the value of the "TRANSP" property indicates:

    BEGIN:VEVENT
    UID:19970901T130000Z-123403@host.com
    DTSTAMP:19970901T1300Z
    DTSTART:19971102
    SUMMARY:Our Blissful Anniversary
    CLASS:CONFIDENTIAL
    CATEGORIES:ANNIVERSARY,PERSONAL,SPECIAL OCCASION
    RRULE:FREQ=YEARLY
    END:VEVENT

### <a name="vtodo"></a>VTODO

Provide a grouping of calendar properties that describe a to-do.

#### Description

A "VTODO" calendar component is a grouping of component properties and possibly "VALARM" calendar components that represent an action-item or assignment. For example, it can be used to represent an item of work assigned to an individual; such as "turn in travel expense today".

The "VTODO" calendar component cannot be nested within another calendar component. However, "VTODO" calendar components can be related to each other or to a "VTODO" or to a "VJOURNAL" calendar component with the "RELATED-TO" property. A "VTODO" calendar component without the "DTSTART" and "DUE" (or "DURATION") properties specifies a to-do that will be associated with each successive calendar date, until it is completed.

#### Examples

The following is an example of a "VTODO" calendar component:

    BEGIN:VTODO
    UID:19970901T130000Z-123404@host.com
    DTSTAMP:19970901T1300Z
    DTSTART:19970415T133000Z
    DUE:19970416T045959Z
    SUMMARY:1996 Income Tax Preparation
    CLASS:CONFIDENTIAL
    CATEGORIES:FAMILY,FINANCE
    PRIORITY:1
    STATUS:NEEDS-ACTION
    END:VTODO

### <a name="vjournal"></a>VJOURNAL

Provide a grouping of component properties that describe a journal entry.

#### Description

A "VJOURNAL" calendar component is a grouping of component properties that represent one or more **descriptive text notes associated with a particular calendar date**. The "DTSTART" property is used to specify the calendar date that the journal entry is associated with. Generally, it will have a DATE value data type, but it can also be used to specify a DATE-TIME value data type. Examples of a journal entry include a daily record of a legislative body or a journal entry of individual telephone contacts for the day or an ordered list of accomplishments for the day.
The "VJOURNAL" calendar component can also be used to associate a document with a calendar date.

The "VJOURNAL" calendar component **does not take up time on a calendar**. Hence, it does not play a role in free or busy time searches - - it is as though it has a time transparency value of TRANSPARENT. It is transparent to any such searches.

The "VJOURNAL" calendar component cannot be nested within another calendar component. However, "VJOURNAL" calendar components can be related to each other or to a "VEVENT" or to a "VTODO" calendar component, with the "RELATED-TO" property.

#### Examples

The following is an example of the "VJOURNAL" calendar component:

    BEGIN:VJOURNAL
    UID:19970901T130000Z-123405@host.com
    DTSTAMP:19970901T1300Z
    DTSTART;VALUE=DATE:19970317
    SUMMARY:Staff meeting minutes
    DESCRIPTION:1. Staff meeting: Participants include Joe\\, Lisa
    and Bob. Aurora project plans were reviewed. There is currently
    no budget reserves for this project. Lisa will escalate to
    management. Next meeting on Tuesday.\\n
    2\. Telephone Conference: ABC Corp. sales representative called
    to discuss new printer. Promised to get us a demo by Friday.\\n
    3\. Henry Miller (Handsoff Insurance): Car was totaled by tree.
    Is looking into a loaner car. 654-2323 (tel).
    END:VJOURNAL

### <a name="class"></a>CLASS

Defines the access classification for a calendar component.

#### Description

An access classification is only one component of the general security system within a calendar application. It provides a method of capturing the scope of the access the calendar owner intends for information within an individual calendar entry. The access classification of an individual iCalendar component is useful when measured along with the other security components of a calendar system (e.g., calendar user authentication, authorization, access rights, access role, etc.). Hence, the semantics of the individual access classifications cannot be completely defined by this memo alone. Additionally, due to the "blind" nature of most exchange processes using this memo, these access classifications cannot serve as an enforcement statement for a system receiving an iCalendar object. Rather, they provide a method for capturing the intention of the calendar owner for the access to the calendar component.

#### Values

classvalue = "PUBLIC" / "PRIVATE" / "CONFIDENTIAL" / iana-token / x-name
Default is PUBLIC

#### Example

CLASS:PUBLIC

### <a name="location"></a>LOCATION

The property defines the intended venue for the activity defined by a calendar component.

#### Description

Specific venues such as conference or meeting rooms may be explicitly specified using this property. An alternate representation may be specified that is a URI that points to directory information with more structured specification of the location. For example, the alternate representation may specify either an LDAP URI pointing to an LDAP server entry or a CID URI pointing to a MIME body part containing a vCard [RFC 2426] for the location.

#### Example

LOCATION:Conference Room - F123, Bldg. 002

LOCATION;ALTREP="http://xyzcorp.com/conf-rooms/f123.vcf":Conference Room - F123, Bldg. 002

### <a name="vfreebusy"></a>VFREEBUSY

Provide a grouping of component properties that describe either a request for free/busy time, describe a response to a request for free/busy time or describe a published set of busy time.

#### Description

A "VFREEBUSY" calendar component is a grouping of component properties that represents **either a request for, a reply to a request for free or busy time information or a published set of busy time information**.

When used to **request** free/busy time information,

-   the "ATTENDEE" property specifies the calendar users whose free/busy time is being requested;
-   the "ORGANIZER" property specifies the calendar user who is requesting the free/busy time;
-   the "DTSTART" and "DTEND" properties specify the window of time for which the free/busy time is being requested;
-   the "UID" and "DTSTAMP" properties are specified to assist in proper sequencing of multiple free/busy time requests.

When used to **reply** to a request for free/busy time,

-   the "ATTENDEE" property specifies the calendar user responding to the free/busy time request;
-   the "ORGANIZER" property specifies the calendar user that originally requested the free/busy time;
-   the "FREEBUSY" property specifies the free/busy time information (if it exists);
-   the "UID" and "DTSTAMP" properties are specified to assist in proper sequencing of multiple free/busy time replies.

When used to **publish** busy time,

-   the "ORGANIZER" property specifies the calendar user associated with the published busy time;
-   the "DTSTART" and "DTEND" properties specify an inclusive time window that surrounds the busy time information;
-   the "FREEBUSY" property specifies the published **busy time information**;
-   the "DTSTAMP" property specifies the date/time that iCalendar object was created.

The "VFREEBUSY" calendar component cannot be nested within another calendar component. Multiple "VFREEBUSY" calendar components can be specified within an iCalendar object. This permits the grouping of Free/Busy information into logical collections, such as monthly groups of busy time information.

The "VFREEBUSY" calendar component is intended for use in iCalendar object methods involving requests for free time, requests for busy time, requests for both free and busy, and the associated replies.

Free/Busy information is represented with the "FREEBUSY" property. This property provides a terse representation of time periods. One or more "FREEBUSY" properties can be specified in the "VFREEBUSY" calendar component.

When present in a "VFREEBUSY" calendar component, the "DTSTART" and "DTEND" properties SHOULD be specified prior to any "FREEBUSY" properties. In a free time request, these properties can be used in combination with the "DURATION" property to represent a request for a duration of free time within a specified window of time.

The recurrence properties ("RRULE", "EXRULE", "RDATE", "EXDATE") are not permitted within a "VFREEBUSY" calendar component. Any recurring events are resolved into their individual busy time periods using the "FREEBUSY" property.

#### Examples

The following is an example of a "VFREEBUSY" calendar component used to **request** free or busy time information:

    BEGIN:VFREEBUSY
    ORGANIZER:MAILTO:jane\_doe@host1.com
    ATTENDEE:MAILTO:john\_public@host2.com
    DTSTART:19971015T050000Z
    DTEND:19971016T050000Z
    DTSTAMP:19970901T083000Z
    END:VFREEBUSY

The following is an example of a "VFREEBUSY" calendar component used to **reply** to the request with busy time information:

    BEGIN:VFREEBUSY
    ORGANIZER:MAILTO:jane\_doe@host1.com
    ATTENDEE:MAILTO:john\_public@host2.com
    DTSTAMP:19970901T100000Z
    FREEBUSY;VALUE=PERIOD:19971015T050000Z/PT8H30M,
    19971015T160000Z/PT5H30M,19971015T223000Z/PT6H30M
    URL:http://host2.com/pub/busy/jpublic-01.ifb
    COMMENT:This iCalendar file contains busy time information for the next three months.
    END:VFREEBUSY

The following is an example of a "VFREEBUSY" calendar component used to **publish busy time information**.

    BEGIN:VFREEBUSY
    ORGANIZER:jsmith@host.com
    DTSTART:19980313T141711Z
    DTEND:19980410T141711Z
    FREEBUSY:19980314T233000Z/19980315T003000Z
    FREEBUSY:19980316T153000Z/19980316T163000Z
    FREEBUSY:19980318T030000Z/19980318T040000Z
    URL:http://www.host.com/calendar/busytime/jsmith.ifb
    END:VFREEBUSY

[calconnect.org document about Freebusy Read URL](https://www.calconnect.org/pubdocs/CD0903%20Freebusy%20Read%20URL.pdf)

### <a name="datetime"></a>Date and Time Component Properties

#### <a name="transp"></a>Time Transparency: TRANSP

This property defines whether an event is transparent or not to busy time searches.

##### Description

Time Transparency is the characteristic of an event that determines whether it **appears to consume time on a calendar**. Events that consume actual time for the individual or resource associated with the calendar SHOULD be recorded as OPAQUE, allowing them to be detected by free-busy time searches. Other events, which do not take up the
individual's (or resource's) time SHOULD be recorded as TRANSPARENT, making them invisible to free-busy time searches.

##### Examples

The following is an example of this property for an event that is transparent or does not block on free/busy time searches:

    TRANSP:TRANSPARENT

The following is an example of this property for an event that is opaque or blocks on free/busy time searches:

    TRANSP:OPAQUE

#### <a name="freebusy"></a>Free/Busy Time: FREEBUSY

The property defines one or more free or busy time intervals.

##### Description

These time periods can be specified as either a start and end date-time or a start date-time and duration. The date and time MUST be a UTC time format.

"FREEBUSY" properties within the "VFREEBUSY" calendar component SHOULD
be sorted in ascending order, based on start time and then end time,
with the earliest periods first.

The "FREEBUSY" property can specify more than one value, separated by
the COMMA character (US-ASCII decimal 44). In such cases, the "FREEBUSY"
property values SHOULD all be of the same "FBTYPE" property parameter
type (e.g., all values of a particular "FBTYPE" listed together in a
single property).

#### Free/Busy Time Type: FBTYPE

The parameter specifies the free or busy time type.

-   The value FREE indicates that the time interval is **free for scheduling**.
-   The value BUSY indicates that the time interval is **busy because one or more events have been scheduled for that interval**.
-   The value BUSY-UNAVAILABLE indicates that the time interval is  **busy and that the interval can not be scheduled**.
-   The value BUSY-TENTATIVE indicates that the time interval is **busy because one or more events have been tentatively scheduled for that interval**.

If not specified on a property that allows this parameter, the default is BUSY.

##### Examples

The following are some examples of this property:

    FREEBUSY;FBTYPE=BUSY-UNAVAILABLE:19970308T160000Z/PT8H30M

    FREEBUSY;FBTYPE=FREE:19970308T160000Z/PT3H,19970308T200000Z/PT1H

    FREEBUSY;FBTYPE=FREE:19970308T160000Z/PT3H,19970308T200000Z/PT1H, 19970308T230000Z/19970309T000000Z

## Footnotes
* <a name="1"></a>[1]: [Calendaring Extensions to WebDAV CalDAV](http://greenbytes.de/tech/webdav/draft-dusseault-caldav-05.html)
* <a name="2"></a>[2]: [Event Component](http://www.kanzaki.com/docs/ical/vevent.html)