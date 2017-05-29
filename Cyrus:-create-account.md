Create a new mailbox
 
    echo 'createmailbox user/example@localhost' | sudo cyradm -u imapuser -w secret localhost

Add user to sasl

    echo 'mypassword' | sudo saslpasswd2 -p -c example

Connect to default calendar with Thunderbird/Lightning for user 'alice' with password 'password'

    http://alice:password@cal.webmedecin.net:8008/dav/calendars/user/alice/Default/

