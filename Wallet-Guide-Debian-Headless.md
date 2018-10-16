## Debian Linux (Headless Terminal)
These steps will help guide you through set up the headless daemon client for the Sirius version in Debian. Debian is officially supported by the project but other distros are not at this time. Community members may be able to help with other distros. Ubuntu 18.04 and Raspberry Pi Raspian Jessie have been confirmed working by the community. Sudo privileges are required.

*Update your distro and install required dependencies*  

`sudo apt-get update && sudo apt-get upgrade && sudo apt-get install build-essential -y && sudo apt-get install libssl-dev -y && sudo apt-get install libdb++-dev -y && sudo apt-get install libboost-all-dev -y && sudo apt-get install libqrencode-dev -y && sudo apt-get install libminiupnpc-dev -y`  

`cd /home/USERNAME/Downloads` (use your own username)

`wget https://github.com/IOCoin/DIONS/releases/download/DIONS-SIRIUS-v5.0.0.0-g2e0786a/dions-demon-sirius-deb-rl.sh`

`chmod +x dions-demon-sirius-deb-rl.sh`

`sudo ./dions-demon-sirius-deb-rl.sh`

There will be a feedback message in the terminal stating the daemon was installed as sampled in the picture. Screenshots reference Ragnorok version but are similar for newer versions.

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap1.png)

Then run the daemon as a background process so we can continue to work within the same terminal window. Running the daemon will create the folder structures.

`iocoind &`

You will be prompted to create an iocoin.conf file with rpcuser and rpcpassword as seen from the terminal feedback. 

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap2.png)

Create the iocoin.conf file using nano. Copy and paste the rpcuser and rpcpassword into the iocoin.conf file.

`sudo nano /home/USERNAME/.iocoin/iocoin.conf`

While in the nano text editor, input your user and password information. Please create a user and your own password. Also, input the supernode information as seen in the sample screenshot below.

`rpcuser=<yourownuser>`  
`rpcpassword=<yourownpassword>`  

`addnode=amer.supernode.iocoin.io`  
`addnode=emea.supernode.iocoin.io`  
`addnode=apac.supernode.iocoin.io`

![](https://github.com/mattenglund/IOC-Community-Wiki/blob/master/iocoinconf.PNG)

Sample folder structure after creating the iocoin.conf file.

![Wallet Folder Structure](https://github.com/mattenglund/wiki-testing/blob/master/debiancap3.png)

Now that the iocoin.conf file has been created, go ahead and start the daemon again with `iocoind`. Now that the daemon is running in the terminal window, reopen a different terminal window. We will work with this new terminal window to interact with the iocoind daemon.

## Useful Cli Commands  
ALWAYS INCLUDE `iocoind` IN FRONT OF COMMAND ex. `iocoind getinfo`

`iocoind &` - start the daemon as background process

`stop` - stop the daemon

`getinfo` - get complete chain information

`backupwallet <folder path>` - creates backup wallet.dat file at specific folder location ex. `iocoind backupwallet /home/matt/Downloads`

`dumpprivkey <walletaddress>` - displays private key within terminal

`getnewaddress` - generates new address

`getstakinginfo` - displays mining and staking information

`listaddressgroupings 0 true` - displays wallet addresses and associated balances

`sendtoaddress <walletaddress> <amount>` - send coins from wallet and displays the txid ex. `iocoind sendtoaddress idDUb8WvqkG9k2zPn442yWDVEe83HKKDCj 10` *IODigital Foundation donation address*

`validateaddress <walletaddress>` - display valid wallet address information

`walletpassphrase <passphrase> <timeout> true` - unlocks wallet for the timeout seconds for staking

Quick reference list of dependency packages needed prior to installing    
`sudo apt-get install build-essential`  
`sudo apt-get install libssl-dev`  
`sudo apt-get install libdb++-dev`  
`sudo apt-get install libboost-all-dev`  
`sudo apt-get install libqrencode-dev`  
`sudo apt-get install libminiupnpc-dev`