# Sending mail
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