# Installing administrative tools #
[<- Main Page](../wiki/Home)

Some users find it helpful to install tools which are going to make administering the server easier. I am going to provide a list of some I find helpful.

## WebMin - Web interface for the server ##
Why? Well because it supports Samba and can be accessed from anywhere provided port forwarding is done in the right way.
```bash
sudo sh -c 'echo "deb http://download.webmin.com/download/repository sarge contrib" > /etc/apt/sources.list.d/webmin.list' &&
wget -qO - http://www.webmin.com/jcameron-key.asc | sudo apt-key add - &&
sudo apt-get update &&
sudo apt-get install webmin -y
```
Webmin can now be accessed from https://server-ip:10000 note the port, it is important.

## Byobu - Terminal improvement ##
While people are most likely not going to be accessing the server often from the command line it is still a useful tool as it allows users to open multiple instances of consoles and do other useful tasks using the console.

It should already be installed with ubuntu 16.04 and can be enabled with:
```bash
byobu-enable
```

However if it needs to be installed then the following commands should be used:
```bash
sudo apt update && sudo apt install byobu -y &&
byobu-enable
```

[Byobu reference. ](https://help.ubuntu.com/community/Byobu)