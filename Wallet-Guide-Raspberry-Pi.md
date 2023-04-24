## Wallets and Guides
All I/O Coin wallet installation files can be found within the I/O Coin Github [Wallet Releases.](https://github.com/IOCoin/DIONS/releases) The official releases are Windows 10, Mac OSX High Sierra, and Debian Linux. The most current bootstrap files are also located at the wallet link above.</p>
We're hoping the guides will help carry you through the installation processes. If there are troubleshooting questions, please visit our [Telegram Support Channel.](https://web.telegram.org/#/im?p=@iodigitalsupport) 

## Raspberry Pi 3 (Headless Terminal)
The Raspberry Pi does not have an officially supported release from the core team. However, the Aurora compiled daemon can be downloaded [here.](https://github.com/mattenglund/IOC-Community-Wiki/releases/tag/Aurora) This guide assumes a fresh install of Raspbian Jessie (do not use Raspian Stretch) [(specifically 07-05-17 Raspian Jessie Lite)](http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2017-07-05/) and direct access to the Raspberry Pi via ssh connection or direct interaction via terminal. Raspberry Pi security settings are outside the scope of this guide. The daemon can also be compiled from source.

*Begin by updating your raspberry pi and installing the required dependencies. This will take a ~15-20 minutes*  

`sudo apt-get update && sudo apt-get upgrade && sudo apt-get install build-essential -y && sudo apt-get install libssl-dev -y && sudo apt-get install libdb++-dev -y && sudo apt-get install libboost-all-dev -y && sudo apt-get install libqrencode-dev -y && sudo apt-get install libminiupnpc-dev -y && sudo apt-get install unzip -y`

Download the daemon at the link above with the following command. This will download the daemon zip file into your `/home/USERNAME` folder. Usually it is home/pi if you've not created a new user account on your pi.

`cd && sudo wget https://github.com/mattenglund/IOC-Community-Wiki/releases/download/Aurora/ioc_rasppi_daemon_sirius_aurora_02-26-19.tar.gz`

Unarchive the tarball file by using  
`tar -xzf ioc_rasppi_daemon_sirius_aurora_02-26-19.tar.gz`

Now change the permissions of the iocoind daemon file  
`sudo chmod 777 iocoind`

Copy `iocoind` into your `usr/local/bin/` folder with  
`sudo cp iocoind /usr/local/bin/`

Now we are ready to run the daemon for the first time by typing `iocoind`. Running the daemon creates the ~/.iocoin folder. It is time to create/modify the iocoin.conf file. The verbiage and screenshots from here are for Debian but it is the same process and file structure from here.

Then run the daemon. Running the daemon will create the folder structures.

`iocoind`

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

The iocoin.conf file has been created, go ahead and start the daemon again with `iocoind &`. Now that the daemon is running in the terminal as a background process, we can continue working in the same terminal window. At this time, the daemon is starting to sync the whole blockchain from the beginning. You can run the `top` command just to make sure iocoind is running. Press q to exit top.

The first command you should use to check if the blockchain is syncing is `iocoind getinfo`. This command will display all the important information about the daemon. You can see connections and blocks coming in.

Also, you can run `tail -f ~/.iocoin/debug.log` at any time to see realtime information. Press ctrl + c to stop tail.

## Useful Cli Commands  
ALWAYS INCLUDE `./iocoind` IN FRONT OF COMMAND ex. `./iocoind getinfo`

`iocoind &` - start the daemon as background process

`stop` - stop the daemon

`encryptwallet mypassphrase` - encrypts the wallet and sets the password for the wallet

`walletpassphrase <passphrase> <timeout> true` - unlocks wallet for the timeout seconds for staking

`getinfo` - get complete chain information

`backupwallet <folder path>` - creates backup wallet.dat file at specific folder location  
ex. `iocoind backupwallet /home/matt/Downloads`

`dumpprivkey <walletaddress>` - displays private key within terminal

`getnewaddress` - generates new address

`getstakinginfo` - displays mining and staking information

`listaddressgroupings` - displays wallet addresses and associated balances

`sendtoaddress <walletaddress> <amount>` - send coins from wallet and displays the txid  
ex. `iocoind sendtoaddress idDUb8WvqkG9k2zPn442yWDVEe83HKKDCj 10` *IODigital Foundation donation address*

`validateaddress <walletaddress>` - display valid wallet address information