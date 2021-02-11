# Summary
This guide provides instructions for:
* Compiling graph-node from source
* Configuring the startup of graph-node


It does not provide instructions for:
* Setting up an Ethereum archive node - it is assumed you have a suitable Ethereum node available per the guidance [here](https://github.com/cryptovestor21/GraphProtocolGuides/wiki/Decide-on-your-Architecture) 
* Specifics on how to configure monitoring

## Acknowledgements and Disclaimer
The contents of this guide has been pulled together from a variety of sources. It has been tested on Ubuntu Server 18.04 and 20.04. Your mileage may vary.

## Prerequisites
This guide is not intended for absolute beginners. It assumes some knowledge of using a linux terminal. Before you get started you will need to have your Ubuntu server instance up and running. Your server will require an internet connection. This guide assumes that you are logged into the server using a non-root account with SUDO access. Security will not be covered in this guide.

It is assumed that you have a user named `node` with SUDO privileges and your operating system is up to date. You can use the following commands to achieve this.
```
adduser node
usermod -aG sudo node
sudo apt update && sudo apt upgrade
sudo apt dist-upgrade && sudo apt autoremove
```

