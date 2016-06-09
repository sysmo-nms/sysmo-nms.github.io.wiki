Set the admin password
----------------------
After install the "admin" password is "password". Edit the *users.xml* file to set a little stronger password for the default admin user.
You will find the file in *$INSTALL_LOCATION/sysmo/etc/* or if you have used one of our repositories in */etc/sysmo-nms/*.

Set the Erlang private Cookie
-----------------------------
Edit the *vm.args* file to define the a strong cookie. Again, the file is located in *INSTALL_LOCATION/sysmo/etc/*.

See the [Erlang documentation concerning cookies](http://erlang.org/doc/reference_manual/distributed.html#id87463) if you want to know more about it.

Then, Start the service
-----------------------
If you have installed the server via one of our repository, run the following:
```sh
$ sudo systemctl enable sysmo
$ sudo systemctl start sysmo
```
else 
```sh
$ $INSTALL_LOCATION/sysmo/bin/sysmo start
```