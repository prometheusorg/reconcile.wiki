Create a new mailbox

    # user is called 'example'
    # replace localhost with cal.webmedecin.net & secret with the actual imapuser password
    echo 'createmailbox user/example@localhost' | cyradm -u imapuser -w secret localhost

Add user to sasl

    # give new user sasl access to imap/caldav/carddav server
    echo 'mypassword' | sudo saslpasswd2 -p -c example

Check if user was added to sasl

    ~$ sudo sasldblistusers2 | grep example
    example@cal: userPassword


Connect to default calendar with Thunderbird/Lightning for user 'alice' with password 'password'

    # directly on port 8008
    http://alice:password@cal.webmedecin.net:8008/dav/calendars/user/alice/Default/
    # using nginx reverse proxy calendar:80 -> cal:8008
    http://alice:password@calendar.webmedecin.net/dav/calendars/user/alice/Default/
 

