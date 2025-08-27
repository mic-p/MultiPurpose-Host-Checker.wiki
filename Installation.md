# Installation
## Download release
- download the .zip|.tar.gz file from [github repo](https://github.com/mic-p/MultiPurpose-Host-Checker/releases/)
- extract it
## Git Clone
git clone https://github.com/mic-p/MultiPurpose-Host-Checker.git

## Install
- Move MPHC somewhere
```
mv MultiPurpose-Host-Checker to /opt/mphc (or somewhere else)
```
- install dependances with:
```
pip install -r requirements.txt
```
- copy configuration templates file from /opt/mphc/template to somewhere (/etc/mphc)
- edit:
	+ mphc.conf
	+ hosts.conf
- test it
```
# as simple as

$ unzip mhpc.zip | tar xzf mphc.zip
$ mv MultiPurpose-Host-Checker /opt/mphc
$ pip install -r /opt/mphc/requirements.txt
$ mkdir /etc/mphc
$ cp /opt/mphc/template/* /etc/mphc
$ nano | vi /etc/mphc/*
$ chmod +rx /opt/mphc/src/main.py
$ ln -s /opt/mphc/src/main.py /usr/local/bin/mphc

$ mphc -c /etc/mphc/mphc.conf -H /etc/mphc/hosts.conf
or
$ mphc -c /etc/mphc/mphc.conf -H /etc/mphc/hosts.conf -n host1_to_check,host2_to_check -D 2

# and for help
$ mphc -h
```
