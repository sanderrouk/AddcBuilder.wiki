# The Program - Interface Explained #
[<- Main Page](../wiki/Home)

The program consists of two parts, the necessary fields for operation, and the console. Below you can see a screenshot of the program and the fields and what to enter explained.

![UI.png](https://bitbucket.org/repo/jMzxg7/images/3963277955-UI.png)

Information, examples below

1 - IP of the machine which is going to be the ADDC.

2 - Username with rights to run commands with sudo.

3 - Password of the username in 2.

4 - The name the ADDC is going to be, it does not need to be the current hostname.

5 - Domain URL and not a fully qualified domain name, just the URL part.

6 - Domain name. E.g. CorpDom

7 - Password of the domain administrator account, needs to follow the admin password rules.

8 - Ip of the gateway, if you don't know it, the route command on the server can point you towards it.

9 - The netmask of the gateway in the following format 255.255.255.0 not /24

10 - Upstream DNS server, if you do not have one or are unsure about it, use the Google DNS server 8.8.8.8.

11 - A tooltip example for Server Ip field.

12 - Console window.

13 - Create ADDC button which is going to run the program. NOTE, it does not check for entries and accepts bad 
entries so be careful about it.

## Example of a successful output with filled in boxes ##
![Screenshot_20160706_014131.png](https://bitbucket.org/repo/jMzxg7/images/293577967-Screenshot_20160706_014131.png)

## What now? ##
Now either test your domain even further with:

```bash
# Replace DOMAIN.NET with your fully qualified domain, needs to be in CAPS
$ kinit administrator@DOMAIN.NET
$ klist
# Replace hostname with the name of the machine and domain.net with your FQD, can be lower case.
$ sudo smbclient -L hostname.domain.net -U 'administrator'
$ sudo smbclient //localhost/netlogon -U 'administrator'
```

Or consult the Samba wiki to start using the domain:
[https://wiki.samba.org/index.php/Main_Page](https://wiki.samba.org/index.php/Main_Page)

[<- Back](../wiki/Home)