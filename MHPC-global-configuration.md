Into the global configuration, we have:
* [global](#global)
* [_generic event handler name_](#event_handler)

# [global]<a name="global"></a>
Into the [global] section is present the generic and program wide configuration. Are present the following options:<br>

```debug = 0```

debug can have values from 0 to 3<br>
2 or 3 are used only by the develop process: MPHC will not apply checks and raise exceptions when errors occurs

```n_checks_simultaneously = 1```

how many checks simultaneously to run. if the value is more than 1, MPHC will use threads<br>

```path_data = /var/lib/mphc```

MPHC cache path for save data


```continue_on_check_problem = True```

do all the check also if a check return problems or error or a value different from 0

```execute_cmd_global_error = /usr/bin/true $c $h $r $f```

If program error occurred (checks or event-handler raise unknown exception), execute a single command at the end of the work<br>
Possible variables passed are:<br>
$c -> check|event name<br>
$h -> host (valid only for events, null otherwise)<br>
$r -> return code from check<br>
$f -> random path to a file that contains the information that the check|event returns to explain the error. It's up to the program called delete it<br>

```logger = syslog```

logger can be: syslog, file or 0|no|false|off (case insensitive)

```logger_syslog_host =```

syslog host, default localhost

```logger_syslog_port =```

syslog port, default local 514

```logger_file = /tmp/mphc.log```

if logger is file, specify the file where save logs

# Event handler<a name="event_handler"></a>
You can create has many Events handler as you want. They need only to have different names. No other restriction are presents.<br>
Below are present an example for every different event handler usable.<br>
Before use _gmail_ event handler, please read [[MPHC gmail]] documentation

## gmail sender<a name="gmail"></a>
```[evth_gmail]
# gmail part. we need only user and pwd
type = gmail
# email address used for send email into event handler
email_from = email@email.tld
email_to = email@email.tld
path_credentials = /home/user/.config/google/credentials.json
path_token = /home/user/.config/google/token.json
```
## smtp sender<a name="smtp"></a>
```
[evth_smtp]
type = smtp
# smtp part. if empty, the connection will be plain
smtp_host =
smtp_port =
smtp_use_tls =
smtp_user =
smtp_password =
# email address used for send email into event handler
address_from = email@email.tld
address_to = email@email.tld
```
## External Command<a name="external_cmd"></a>
```
[evth_cmd]
# cmd part. execute a cmd when event happends
type = cmd
execute_cmd = /usr/bin/true $c $h $r $f
```
