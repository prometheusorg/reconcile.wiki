## Cyrus caldav

Caldav specific installation instructions:

https://cyrusimap.org/imap/download/installation/http/caldav.html

### Usage
Creation of the default calendar happens upon first auth, eg by adding this url in a caldav client (Thunderbird/Lightning)
http://bob:password@cal.webmedecin.net:8008/dav/calendars/user/bob/Default/

or by setting

    caldav_create_default: 1

Current settings /etc/imapd.conf

    ```
    # Create the ‘Default’ calendar if it doesn’t already exist
    caldav_create_default: 1

    # Create the ‘Attachments’ calendar if it doesn’t already exist
    caldav_create_attach: 1

    # Create the ‘Inbox’ and ‘Outbox’ calendars if they don’t already exist
    caldav_create_sched: 1
    ```