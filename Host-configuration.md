The host file configuration is the location where all the Host configurations are made.<br>
The [DEFAULT] section is automatically inherited by the child sections present and every child section can overwrite the option setting it to a different value<br>
The parameters set into the [DEFAULT] are applied for all the hosts is not overwritten by specific host configuration.<br>

There are two different section types:
* [DEFAULT section](#default_section)
* [_Generic_host_name_](#hostname)

# [DEFAULT] section<a name="default_section"></a>
```check_no_less_than = 3m```

Check cannot be take place before s|m|h|d the last run

```on_event = evth_smtp```

Default event handler on negative or error check run.<br>
Event name must exists and defined into the [[MHPC global configuration]]

```check = icmp```

Default check is icmp. Only one check can be applied at a time

```priority = 1```

Default run priority for the hosts. Every host has the same priority

```host_enable = 0```

Enable or disable all the hosts. If the value is 0, host aren't loaded and checked. Value can be overwritten in every host configuration

# Generic_host_name<a name="hostname"></a>
Every host shall have:
- a unique name enclosed between "[" and "]". Unless "host_details_path" parameters is set, the name is used as hostname where apply the check.<br>
- no other if [DEFAULT] section contains the "check" and "on_event" parameter

Every host definition includes the specific check configuration (please refer to the documentation for individual check) except for the _host_details_path_ option.

## host_details_path option
The host_details_path option tells to read the host list from an external text file (see below example). MPHC will apply the Host configuration to every host found on the host_details_path file.

## Example 1 (simplest)
```
[8.8.8.8]
# no check or on_event set, inherit from default
```
this host definition is enough for MPHC for check if 8.8.8.8 replies at icmp request and send smtp email otherwise

## Example 2 (host_details_path)
```
[microsoft]
check = http_diff
# specify the full path of the file where load the host details
host_details_path = /path/mphc_microsoft.conf
# on event inherit from default
on_event = evth_cmd
```
this host definition tells MPHC to read the host files from _/path/mphc_microsoft.conf_ and apply the _http_diff_ check, executing the _evth_cmd_ if found some problems

## Example 3 (fs_changes)
```
[/home]
# verify and execute event on local path tree change
check = fs_changes
skip_hidden = True
```
this host definition tells MPHC apply the _fs_changes_ check to _/home_ path

# Checks documentation
See [checks documentation](wiki/#checks_available) for a better understanding of how to use checks