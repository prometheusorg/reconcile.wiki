## Debian Stretch packages
 * cyrus-imapd (2.5.10-3)
 * cyrus-caldav (2.5.10-3)
 * sasl2-bin (2.1.27~101-g0780600+dfsg-3) Cyrus SASL - administration programs for SASL users database
 * cyrus-clients (2.5.10-3) Cyrus mail system - test clients This package contains client tools to test the Cyrus IMAPd suite. It contains the mupdatetest, sivtest, smtptest, lmtptest, imtest and pop3test tools which can be used to interactively talk to a mupdate, Sieve, SMTP, LMTP, IMAP or POP3 server. The clients are fully SASL-enabled for authentication
 * cyrus-admin This package provides the administrative tools for the Cyrus IMAPd suite. It contains the cyradm tool which can be used to administer both local and remote Cyrus mail systems. It also contains sieveshell and its deprecated cousin installsieve, which can be used to manage sieve scripts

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
    sudo apt-get install cyrus-imapd cyrus-caldav sasl2-bin cyrus-clients -y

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

We need to make Sendmail aware of the fact we are using the Cyrus IMAP server: modify the /etc/mail/sendmail.mc file. Add this line before the MAILER_DEFINITIONS section:

    define(`confLOCAL_MAILER', `cyrusv2')dnl

And right below MAILER_DEFINITIONS, add this:

    MAILER(`cyrusv2')dnl

This enables the cyrusv2 mailer for local mail delivery. This is a sendmail property that tells sendmail it’s talking to Cyrus. (Cyrus 3.x works with this property, despite the naming confusion.)

Next, we run a script that takes the /etc/mail/sendmail.mc file and and prepares it for use by Sendmail. This may take some time.

    sudo sendmailconfig

Last step is already done by Debian packages: "One last thing we need to do for LMTP to work with Sendmail is to create a folder that will contain the UNIX socket used by Sendmail and Cyrus to deliver/receive emails"

    sudo ls -alh /var/run/cyrus
    total 0
    drwxr-xr-x  3 cyrus mail  60 mai   26 23:44 .
    drwxr-xr-x 23 root  root 880 mai   27 23:12 ..
    drwxr-x---  2 cyrus mail  40 mai   26 23:44 socket

### 6. Protocol ports

    cat /etc/services

imap is not in the list (imap2 & imaps are), i didn't add anyting

### 7 Configuring cyrus

Add imapuser to admins in /etc/imapd.conf

#### Create directory structure

Before you launch Cyrus for the first time, create the Cyrus directory structure: (DO NOT use mkimap which is nowhere to be found on Debian, instead user makedirs)

    $ sudo su cyrus -c '/usr/lib/cyrus/bin/makedirs /etc/imapd.conf'
    Creating/updating cyrus control directories in /var/lib/cyrus...
    Creating/updating partition spool /var/spool/cyrus/mail...
    Creating/updating partition spool /var/spool/cyrus/news...
    Trying to optimize Cyrus partitions, edit /etc/default/cyrus-imapd to disable...
