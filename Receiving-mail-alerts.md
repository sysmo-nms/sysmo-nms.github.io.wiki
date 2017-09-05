# Configuration for sending mail on each status change
For the sysmo-core application to send mails on each status move, edit the */etc/sysmo-nms/sysmo.properties* file.
For example:
```
#######################
# Mail configuration #
#######################

# the smtp server
mail_smtp_server=smtp.mydomain.fr

# if smtp server require authentication #
#mail_user_name=myusername
#mail_user_password=mypassword

# the from mail messages
mail_from=sysmo@supmachine.mydomain.fr

# to effectively receive mails
mail_to=system@mydomain.fr

```
Note that this is a very simple mail system, wich do not support multiple recipients or groups.
A running server will send every status change to the recipient. On application restart, the state of send alerts is not kept. This meen, you will receive a mail for each check on reboot.