Create a new mailbox

    # user is called 'example'
    # replace localhost with cal.webmedecin.net & secret with the actual imapuser password
    echo 'createmailbox user/example@localhost' | cyradm -u imapuser -w secret localhost

Add user to sasl

    # give new user sasl access to imap/caldav/carddav server
    echo 'mypassword' | sudo saslpasswd2 -p -c example

Connect to default calendar with Thunderbird/Lightning for user 'alice' with password 'password'

    http://alice:password@cal.webmedecin.net:8008/dav/calendars/user/alice/Default/

