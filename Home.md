Welcome to the MultiPurpose-Host-Checker wiki!

# Table of Contents
1. [Home page - This page](Home)
2. [Base configuration](#Features)
3. [Base configuration](#Base_configuration)
4. [Checks](#checks_available)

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

# Base configuration<a name="base_config"></a>
* [MPHC base configuration](mphc_default_config)
* [MPHC host configuration](mphc_host_config)

# Checks available<a name="checks_available"></a>
* [icmp](check_icmp): check with ping program the reachability of a host
* http_diff: check if one or more webpages is changed from last check
* http_ok: check if a webserver reply with status code 200
* fs_exists: check if a file or directory exists and if not, alert
* fs_changes: check if someone modify your files
* dns_change: check if DNS record is changed from the last check
* [restic_snapshots](checksrestic): verify if there is enought snapshots in the time period specified
* other soon stay tuned or open a feature request

# Event handler
* [email_gmail](event_gmail): Send email with gmail. MPHC handle correctly OAuth2 protocol. See documentation for more details
* [email_smtp](event_smtp): Send email via smtp protocol. See the documentations for more details
* [execute_cmd](event_cmd): Execute a command. See the documentations for more details

# Installation
Installation can be done with:
* git pull
* downloading last release