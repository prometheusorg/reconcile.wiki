## Debian Stretch packages
 * cyrus-imapd (2.5.10-3)
 * cyrus-caldav (2.5.10-3) 
 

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

    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install cyrus-imapd cyrus-caldav -y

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