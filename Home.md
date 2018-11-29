# UChain Testnet

## What is UChain

Uchain is the first public infrastructure blockchain specifically designed for the global sharing economy. Along with other sharing economy enterprises, Uchain aims to build its underlying blockchain network to solve the current problems of trust and data abuse. Exercising API's and SDK's provided by UChain , all sharing economy enterprises are able to issue their own token and build their application on top of the UChain network, together making UChain a better global autonomous sharing economy ecosystem.

## How to Join UChain Testnet

### Step 1: Install Iris on Your Server

First you can download the UChain.zip file from [resource](https://github.com/UCHAIN-WORLD/uchain-fullnode/releases) to get **ucd** and **uc-cli** which match your OS version. On Linux, you can 
```sh
$ tar zxvf UChain.zip && sudo ln -s /<path to your ucd>/ucd /usr/local/bin/ucd && ln -s /<path to your uc-cli>/uc-cli /usr/local/bin/uc-cli
$ which ucd
/usr/local/bin/ucd
```
if you see above, you have installed UChain successfully.
on Mac OS, you will need extra steps:
```sh
chmod 777 ucd.dms
chmod 777 uc-cli.dms
```
### Step 2: Run a Full Node

Please refer to uchain-fullnode/etc/uc.conf to config your local settings(Apple OS should be under ~/Library/Application\ Support/UChain, while linux is under ~/.UChain), here is a example:
```
[network]
identifier = 12345688
self = 192.168.16.11:5682
seed = 116.62.237.233:5682

[server]
log_level = DEBUG
mongoose_listen = 0.0.0.0:8820
websocket_listen = 0.0.0.0:8821
```
the **identifier** is the ID of the blockchain **self** is your IP, **seed** is the seed node for synchronize.
After the configration,you can start the ucd and it should run as expected.

### Step 3: Start testing

Before you can start our intresting functional testing, you should create you account, that's simple, just type uc-cli ${your account name} ${your account password} in your command line and keep th mnemonic word in your mind. You can now give you address to us and we can give you ucn bits or mining privilege.

##  Useful Links
* github: https://github.com/uchain-world
