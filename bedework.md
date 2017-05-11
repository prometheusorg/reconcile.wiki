## Quick install
 * https://www.apereo.org/projects/bedework/download
Bedework requires Java Dev Kit 7 but JDK 8 seems to work fine too.
### Test on Ubuntu Server 16.04
#### JDK8
First console

    wget http://dev.bedework.org/downloads/3.10.4/quickstart-3.10.4.zip
    sudo apt-get install --yes default-jdk unzip
    unzip quickstart-3.10.4.zip
    cd quickstart-3.10.4
    export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
    \# start ApacheDS ldap directory server for Bedework on port 10389
    ./bw dirstart

Second console

    # First time deploy only:
    ./bw deployConf
    #  Starts Bedework core services in JBoss on port 8080 (and several others)
    # The -debug flag places debugging information in the log.
    # You will want to remove this flag at the point of going production
    ./startjboss -debug 

  
### default passwords

#### JMX-Console
https://wiki.jasig.org/display/BWK310/The+JMX-Console
User name: admin
Password: bWjmx00

#### users 

## Customize
 * JBoss 5.1, released in 2009, is obsolete. JBoss now is the commercial version.
 * Community version has been renamed [WildFly](https://en.wikipedia.org/wiki/WildFly)
 * [BDW 10.1 WildFly upgrade wiki](https://wiki.jasig.org/display/BWK310/Wildfly)