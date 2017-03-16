Configure SNMP on BSD
=====================

These commands are ran on a FreeBSD machine. Adapt it to your BSD distribution. All of them (OpenBSD, NetBSD), uses "bsnmpd" daemon. It should works the same.

Install additional snmp module to expose memory and CPU usage:
```sh
root@freebsd# pkg install bsnmp-ucd
```

Edit /etc/rc.conf to enable snmpd at startup
```sh
[...]
bsnmpd_enable="YES"
[...]
```

Edit /etc/snmpd.conf and modify these lines
```sh
[...]
read := "superSecure"
[...]
begemotSnmpdModulePath."mibII"  = "/usr/lib/snmp_mibII.so"
begemotSnmpdModulePath."ucd"    = "/usr/local/lib/snmp_ucd.so"
[...]
```

Then start the daemon:
```sh
root@freebsd# service bsnmpd start
```

Try:
```sh
$ snmpwalk -v 2c -c superSecure your_freebsd_machine
[...]
SNMPv2-MIB::sysContact.0 = STRING: Root <root@localhost> (configure /etc/snmp/snmp.local.conf)
SNMPv2-MIB::sysLocation.0 = STRING: Unknown (edit /etc/snmp/snmpd.conf)
SNMPv2-MIB::sysORLastChange.0 = Timeticks: (6) 0:00:00.06
SNMPv2-MIB::sysORID.1 = OID: SNMP-MPD-MIB::snmpMPDCompliance
SNMPv2-MIB::sysORID.2 = OID: SNMP-USER-BASED-SM-MIB::usmMIBCompliance
SNMPv2-MIB::sysORID.3 = OID: SNMP-FRAMEWORK-MIB::snmpFrameworkMIBCompliance
SNMPv2-MIB::sysORID.4 = OID: SNMPv2-MIB::snmpMIB
SNMPv2-MIB::sysORID.5 = OID: TCP-MIB::tcpMIB
SNMPv2-MIB::sysORID.6 = OID: IP-MIB::ip
[...]

```

## Et voila!