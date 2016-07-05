# Setting up a blank Ubuntu 16.04 Server for ADDC deployment #
[<- Main Page](../wiki/Home)     |     [Running the program - Interface explained ->](../wiki/The%20Program%20-%20Interface%20Explained)

## 1. Download Ubuntu 16.04 Server 
You can find a download from their website: [http://www.ubuntu.com/download/server](http://www.ubuntu.com/download/server)

## 2. Install it onto a server
Install the Ubuntu server onto a machine you are going to be using(works fine on virtual machines as well). 
**NOTE** While installing the server software you are going to be prompted with a package selection, you can use that to install openssh-server, however it is recommended to install it after updating and upgrading packages first. See next step.

## 3. Install necessary packages.
After finishing the server install it is highly recommended to update and upgrade packages. Additionally there are two thing which are going to be needed. A package which enables ssh and the krb5-user package. If you have no preferences to ssh packages then the recommended way to go is the openssh-server package. Use the following lines to install packages (copy paste will work):
**Information regarding krb5-user prompts is provided below.**
```bash
# If you run into troubles use apt-get instead of apt
# Feel free to skip openssh-server package, but you will need to provide some other package instead.
sudo apt update && sudo apt upgrade -y &&
sudo apt install openssh-server krb5-user -y
```