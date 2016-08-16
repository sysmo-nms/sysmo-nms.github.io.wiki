Deploying Sysmo Workers
=======================
"Sysmo workers" are services running on other machines than the main Sysmo-core server to offer resources to execute NChecks modules.

Workers regularly try to connect to the main server, and if they succeed declare themself has a possible resource.

The Sysmo-core server balance the load between all known workers and his own NChecks resource.

## Runtime dependencies
* Java JDK version 7 minimum

## Building Worker

To build workers, you will need:
* Java JDK version 7 minimum
* A Go compiler >= 1.4
* make

```sh
$ git clone https://github.com/sysmo-nms/sysmo-worker.git
$ cd sysmo-worker
$ make
```

Your worker is now built at ./sysmo-worker.tar.gz.

### Deploying

Java JRE >= 7 must be present on the target machine.

By default, workers expect to be in the /opt directory. We are going to follow this convention for simplicity. You can change this behaviour by editing the *$INSTALL_LOCATION/sysmo-worker.properties* file.

Once your sysmo-worker.tar.gz is located on the target machine, run the following:
```sh
$ sudo tar xzvf sysmo-worker.tar.gz -C /opt
```
Setuid for pping
```sh
$ sudo chown root /opt/sysmo-worker/utils/pping
$ sudo chmod 4755 /opt/sysmo-worker/utils/pping
```

### Configuration
Workers must know where are the main sysmo-core server and state server (Presently the State server is built in the Core).

Edit /opt/sysmo-worker/sysmo-worker.properties and modify the "master_node" property. Example if your sysmo-core server IP address is 192.168.0.1:
```
...
master_node=sysmo-erlang@192.168.0.1
master_cookie=ERLANG-COOKIE-STRING
state_server=192.168.0.1
state_server_port=9760
...
```
* the ERLANG-COOKIE-STRING must match the cookie of the sysmo-core main server (*see $INSTALL_DIR/etc/vm.args* on the Sysmo-Core server).
* the *state_server_port* must match the one defined on sysmo-core main server (*see $INSTALL_DIR/etc/sysmo.properties* on the Sysmo-Core server).

### Launch
To start a worker:
```sh
$ /opt/sysmo-worker/bin/sysmo-worker /opt/sysmo-worker/sysmo-worker.properties
```

Have Fun!