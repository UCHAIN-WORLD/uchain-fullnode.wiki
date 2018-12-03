# UChain Testnet

## How to Join UChain Testnet

### Step 1: Download UChain binary execution file on your computer and give it right to execute.

First download the UChain zipped file from [resource](https://github.com/UCHAIN-WORLD/uchain-fullnode/releases) to which match your OS type. 

Second unzip the file to get ucd and uc-cli. 
```linux:
$ tar -zxvf UChain-linux.tar.gz 
```
or(for mac)
```mac:
$ tar -xvzf UChain-mac.tar.gz 
```

Third give ucd and uc-cli right to execute(this is not needed for windows):
```sh
chmod 777 ucd
chmod 777 uc-cli
```
### Step 2: Run a Full Node
```
./ucd
```
![image](https://raw.githubusercontent.com/wiki/yangguanglu/pics/ucdrun.jpg)

### Step 3: Start testing
Open a new terminal and use uc-cli to test.

List all the commands.
```
./uc-cli
```
Get one command usage for example:
```
./uc-cli createaccount -h
```

Guide the usage to Test for example:
```
./uc-cli createaccount testexample 123456
```
![image](https://raw.githubusercontent.com/wiki/yangguanglu/pics/createaccounttest.jpg)

Before you start our intresting functional testing, you should create your account and that's the example.Please keep the mnemonic word in your mind. Then you can give your address to us on the telegram and we can give you ucn bits to test.

### Step 4: Submit bug when you find one.
https://github.com/UCHAIN-WORLD/uchain-fullnode/issues/new

![image](https://raw.githubusercontent.com/wiki/yangguanglu/pics/submitissue.jpg)


##  Useful Links
* Command lines of UChain: https://github.com/UCHAIN-WORLD/uchain-fullnode/wiki/commands
* For development of UChain: https://github.com/uchain-world
