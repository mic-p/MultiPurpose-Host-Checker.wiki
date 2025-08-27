Welcome to the MultiPurpose-Host-Checker wiki!

# Table of Contents
* [Features](#Features)
* [MPHC usage concepts](#Concepts)
* [Base configuration](#base_config)
* [Startup and command line](#command_line)
* [Checks available](#checks_available)
* [Event handler](#event_handler)
* [Installation](#installation)

_MPHC_ is a program for check with simplicity your Hosts in a Multi Purpose manner.<br>
_MPHC_ programs was developed with a simple rule in mind: **user should take no more than 4 (four) minutes to install and use it!**<br>

# Why MPHC ?
* MPHC is not a complete monitoring system like Zabbix, Nagios or Solarwinds. No dashboards, graphs, trends, statistics are provided.
* MPHC helps you to control the behavior and the state of your hosts. It's up to you choose what and when MPHC will check your hosts.

# Features
* Check your hosts and notify you if anything changes or an event occurs.
* Very simple configuration with .ini style files
* Works on Linux and Windows (and all the other platforms that runs Python)
* Usable with cron (*nix) or Task Scheduler (Windows)
* Extendible: do you know Python? You can write your checks and event handler in minutes without change the MPHC core
* Production ready. MPHC is heavy tested for months in production environments to monitor company and internet hosts

# Concepts
MPHC use some simple concepts:
* Host: The address to monitor and control with a Check
* Checks: The method to use for verify the Host
* Events handler: If a Check returns an error or a message, the event handler notifies the user according the specification

You can create has many Host and Events handler as you want. They need only to have different names. No other restriction are presents.<br>
Checks are hard coded into MPHC, but if you are a developer you can simply add a new one (don't forget to create a Pull request!)

# Base configuration<a name="base_config"></a>
MPHC use only two text file for the whole configuration with a very simple .ini style files.<br>
There are two templates you can start with, copying and modifying them according to your needs<br>

The [DEFAULT] section is automatically inherited by the child sections present and every child section can overwrite the option setting it to a different value. See [INI file structure](https://docs.python.org/3/library/configparser.html#supported-ini-file-structure) from python documentation for a complete explanation.

The configuration files are:
* [[MHPC global configuration]]: MPHC program and Check configuration.
* [[Host configuration]]: Host configuration. Every section represent a Host

# Startup and command line<a name="command_line"></a>
Tipical usage of MPHC is a Cron or Task Scheduler with:<br>
```/usr/bin/mphc -H /etc/mphc/hosts.conf -c /etc/mphc/mphc.conf```

where the complete command line switch are: 
```usage: mphc [-h] [-H HOSTS] [-c CONFIG] [-n HOST_CHECK] [-D DEBUG]

options:
  -h, --help            show this help message and exit
  -H, --hosts HOSTS     File where load hosts
  -c, --config CONFIG   Configuration file
  -n, --host_check HOST_CHECK
                        Hostname(s) to check. Split them by ','
  -D, --debug DEBUG     Force development debug, overwritting the configuration value
```

# Checks available<a name="checks_available"></a>
* [[Check icmp]]: check with ping program the reachability of a host
* [http_diff](check_http_diff): check if one or more webpages is changed from last check
* [http_ok](check_http_ok): check if a webserver reply with status code 200
* [fs_exists](check_fs_exists): check if a file or directory exists and if not, alert
* [fs_changes](check_fs_changes): check if someone modify your files
* [dns_change](check_dns_change): check if DNS record is changed from the last check
* [restic_snapshots](check_restic): verify if there is enough restic snapshots in the time period specified

# Event handler<a name="event_handler"></a>
* [Gmail](wiki/MHPC-global-configuration#gmail-sender): Send email with gmail. MPHC handle correctly OAuth2 protocol. See documentation for more details
* [Smtp](wiki/MHPC-global-configuration#smtp-sender): Send email via smtp protocol. See the documentations for more details
* [Execute_cmd](wiki/MHPC-global-configuration#external-command): Execute a command. See the documentations for more details

# Installation<a name="installation"></a>
Installation can be done with:
* git pull
* downloading last release