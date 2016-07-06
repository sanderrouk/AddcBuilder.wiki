# Setting up a blank Ubuntu 16.04 Server for ADDC deployment #
[<- Main Page](../wiki/Home)     |     [Running the program - Interface explained ->](../wiki/The%20Program%20-%20Interface%20Explained)

## 1. Download Ubuntu 16.04 Server 
You can find a download from their website: [http://www.ubuntu.com/download/server](http://www.ubuntu.com/download/server)

## 2. Install it onto a server
Install the Ubuntu server onto a machine you are going to be using(works fine on virtual machines as well). 
Be sure to write down the admin username and password which you used to install the server with.
**NOTE** While installing the server software you are going to be prompted with a package selection, you can use that to install openssh-server, however it is recommended to install it after updating and upgrading packages first. See next step.

**Recommended: Since this is going to be your ADDC, you should chose to run security updates automatically!**

![Screenshot_20160705_233028.png](https://bitbucket.org/repo/jMzxg7/images/3520292570-Screenshot_20160705_233028.png)

## 3. Install necessary packages.
After finishing the server install it is highly recommended to update and upgrade packages. Additionally there are two thing which are going to be needed. A package which enables ssh and the krb5-user package. If you have no preferences to ssh packages then the recommended way to go is the openssh-server package. Use the following lines to install packages (copy paste will work):
**Information regarding krb5-user prompts is provided below.**
```bash
# If you run into troubles use apt-get instead of apt
# Feel free to skip openssh-server package, but you will need to provide some other package instead.
sudo apt update && sudo apt upgrade -y &&
sudo apt install openssh-server krb5-user -y
```

### 3.1. Answering krb5-user installation prompts.
Honestly you can answer what ever you want to those prompts as long as its consistent as the script is going to be rewriting the answers anyways. What is important is that you answer them consistently, what this means is that if you answer the realm prompt with domain.net then the servers need to be server.domain.net. The realm does not need to contain a dot but the server string does need at least one dot separating the server name from the realm because of the way the java program works. For reference see below: 
![Screenshot_20160706_001528.png](https://bitbucket.org/repo/jMzxg7/images/2974733858-Screenshot_20160706_001528.png)
![Screenshot_20160706_001630.png](https://bitbucket.org/repo/jMzxg7/images/830907077-Screenshot_20160706_001630.png)

## 4. Finishing up
Essentially at this point the server is ready for interaction with the program. There are still a few things you might want to do.

* Find out local ip and netmask of the server, write them down or memorize them.
```bash
# Make sure you are looking at the correct interface and not loopback (Correct ip is not 127.0.0.1)
ifconfig
```

* Find out the gateway of your server, write this down as well.
```bash
route
```

* Give your server a static IP lease. If you have access to the router which is providing the server with its current IP lease, you could set it a static IP lease, that way if a connection is interrupted for a longer period the IP does not get leased to another client and thus will avoid problems in the long run.

* Optionally install packages which are going to be installed by the script, you will have more feedback and the script will work faster if you do this.
```bash
sudo apt install attr build-essential libacl1-dev libattr1-dev \
   libblkid-dev libgnutls-dev libreadline-dev python-dev libpam0g-dev \
   python-dnspython gdb pkg-config libpopt-dev libldap2-dev \
   dnsutils libbsd-dev attr krb5-user docbook-xsl libcups2-dev acl ntp ntpdate winbind
```

From here continue with [Running the program - Interface explained ->](../wiki/The%20Program%20-%20Interface%20Explained)
