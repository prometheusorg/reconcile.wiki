Create a new mailbox    
    echo 'createmailbox user/example@localhost' | sudo cyradm -u imapuser -w secret localhost

Add user to sasl
    echo 'mypassword' | sudo saslpasswd2 -p -c example

