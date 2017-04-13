Install Sysmo Core
==================

## Centos 7
Use the yum "unstable" repository to get the latest builds on CentOS 7:
```sh
$ sudo curl https://repos.sysmo.io:9000/unstable/CentOS/7/sysmo-core.repo > /etc/yum.repos.d/sysmo-core.repo
$ sudo yum update
$ sudo yum install sysmo-core
```

## Debian 8
...