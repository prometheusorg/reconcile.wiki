Welcome to the reconcile wiki!

### Open source CalDAV CardDAV servers

  * [Comparison of CalDAV and CardDAV implementations]

#### Calendar and Contacts Server
  * Python
  * Apache 2.0 License
  * https://www.calendarserver.org/
  * https://github.com/apple/ccs-calendarserver.git
  * sudo aptitude install calendarserver

#### Problems
  * made by Apple
  * Ubuntu/Debian package calendarserver (7.0+dfsg-2 and others) is broken since december 2016
  * compilation on Ubuntu 16.04 LTS fails for now

#### Debework
  * Java
  * Apache 2.0 License
  * https://www.apereo.org/projects/bedework
  * version 3.10 on VCS
  * version 4 is already developed on GitHub: https://github.com/Bedework
  * LOTS of [features](https://www.apereo.org/projects/bedework/bedework-features)
    * CalDAV scheduling (IETF draft)
    * *VPOLL* = *doodling*
    * "Bedework Sometime": scheduling assistant https://github.com/Bedework/bw-sometime
    * lots of clients
  
[47 mn video by one of the main developers](https://www.youtube.com/watch?time_continue=38&v=nYZoufGfV6c)

Bedework is the most complex of the open source calendar servers; it not only provides the calendar event subscription and synchronization service, but it also implements a slick Web front-end end usable as a calendaring client in its own right. Bedework feeds can integrate server-provided RSS content as well, which could make it a good choice for a unified public portal.

That complexity does come at a price, though. Bedework has a comparatively heavy system requirements load. For starters, it is written in Java, and designed to run on the Apache Tomcat application server. In addition, it requires JBoss, Apache Directory Server (DS), Derby, ActiveMQ, and Ant.

Features-wise, Bedework can use either CalDAV or the iCalendar Transport-Independent Interoperability Protocol (iTIP) as its connection protocol, and it supports both the CalDAV Scheduling Extensions and VVENUE draft specifications, which are used for meeting and room scheduling. The front-end adds several advanced features, such as public event submissions and three types of calendar (private, public, and group). It supports Free/Busy information, but not VTODO, and it does not yet support email notification, although this is on the roadmap.

[Comparison of CalDAV and CardDAV implementations]: https://en.wikipedia.org/wiki/Comparison_of_CalDAV_and_CardDAV_implementations#Server_implementations