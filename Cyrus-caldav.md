## Cyrus caldav

Caldav specific installation instructions:

https://cyrusimap.org/imap/download/installation/http/caldav.html

### Usage
Creation of the default calendar happens upon first auth, eg by adding this url in a caldav client (Thunderbird/Lightning)
http://bob:password@cal.webmedecin.net:8008/dav/calendars/user/bob/Default/

or by setting

    caldav_create_default: 1