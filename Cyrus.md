## Debian Stretch packages
 * cyrus-imapd (2.5.10-3)
 * cyrus-caldav (2.5.10-3)
 * sasl2-bin (2.1.27~101-g0780600+dfsg-3) Cyrus SASL - administration programs for SASL users database

## Docker
* Ansible role for Docker management https://github.com/arc-ts/ansible-role-docker

This basic Docker image forked from Linagora will do for initial testing:

https://github.com/prometheusorg/cyrus-docker
    cyrus with 'cyrus' as a password, admin account
    bob with 'bob' as a password
    alice with 'alice' as a password

Usage:

    # build container directly from git repository
    docker build -t cyrus:1.0 https://github.com/quynhn/cyrus-docker.git
    # run container
    docker run -d cyrus:1.0
    # list running containers
    docker ps
    # enter the container "name_of_container" by executing a bash
    docker exec -it name_of_container bash
    # check that cyrus is running
    service cyrus-imapd status


## Cyrus documentation
This page has the basics about how to install, configure and run Cyrus. It relies heavily on Debian & Debian packages:

https://cyrusimap.org/imap/developer/basicserver.html

## install cyrus imapd with caldav & carddav on Debian 9 Stretch
* Following https://cyrusimap.org/imap/developer/basicserver.html but with Debian packages
* Cyrus Debian mailing list: http://lists.alioth.debian.org/cgi-bin/mailman/listinfo/pkg-cyrus-imapd-debian-devel
* Cyrus Debian mailing list archive: http://lists.alioth.debian.org/pipermail/pkg-cyrus-imapd-debian-devel/

### 1. + 2. Install packages
    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install cyrus-imapd cyrus-caldav sasl2-bin -y

    │ The Cyrus mail and news spools, as well as users' sieve scripts, can be      │ 
    │ removed when the package is purged.                                          │ 
    │                                                                              │ 
    │ This question only applies to the default spools and sieve script            │ 
    │ directories in /var.  If you modified their location in imapd.conf, the new  │ 
    │ locations will not be removed; just the old ones in /var.                    │ 
    │                                                                              │ 
    │ Remove the mail and news spools?                                             │ 
    │                                                                              │ 
    │                     <Yes>                        <No> 

I chose Yes for the tests.

### 3. Setup the cyrus:mail user and group

Already done by packages.

    ```
    ~$ getent group mail
    mail:x:8:
    ```

    ```
    ~$ getent passwd cyrus
    cyrus:x:111:8:Cyrus Mailsystem User,,,:/var/spool/cyrus:/bin/sh
    # documentation has a slightly different ouptut:
    # cyrus:x:999:8:Cyrus IMAP Server:/var/lib/imap:/bin/bash
    ```

### 4. Setting up authentication with SASL

* Create a saslauth group and add the cyrus user to the group, so Cyrus can access SASL. (on Debian, this group is called ‘sasl’: adjust the following commands to suit.) : done by Debian:
    ```
    ~$ groups cyrus
    cyrus : mail sasl
    ```

* Change the default SASL configuration in /etc/default/saslauthd.

  * Make sure that the START option is set to yes (START=yes) and
  * Set the``MECHANISMS`` option to sasldb (MECHANISMS="sasldb").

* Start the SASL auth daemon:
    ```
    /etc/init.d/saslauthd start
    ```
    echo 'secret' | saslpasswd2 -p -c imapuser
    testsaslauthd -u imapuser -p secret
    0: OK "Success."

### 5. Setup mail delivery from your MTA

    sudo apt-get install -y sendmail


