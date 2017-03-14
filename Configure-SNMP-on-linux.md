Configure SNMP on Linux
=======================

Install and start snmpd. The following example is made on a CentOS machine. Adapt to your own distribution.
```sh
$ sudo yum install net-snmp net-snmp-utils
$ sudo systemctl enable snmpd
$ sudo systemctl start snmpd
```

Edit /etc/snmp/snmpd.conf (This is a minimal config file giving all acess to the "superSecure" community).
```sh
#       sec.name   source        community
com2sec superAdmin default       superSecure

#       groupName      securityModel securityName
group   superGroup     v2c           superAdmin

#       name           incl/excl     subtree         mask(optional)
view    superView      included      .1

#       group          context sec.model sec.level prefix read          write  notif
access  superGroup     ""      v2c       noauth    exact  superView     none   none

```

Then restart the daemon:
```sh
$ sudo systemctl restart snmpd
```

Try:
```sh
$ snmpwalk -v 2c -c superSecure 127.0.0.1
```