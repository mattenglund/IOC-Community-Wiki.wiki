## Wallets and Guides
All I/O Coin wallet installation files can be found within the I/O Coin Github [Wallet Releases.](https://github.com/IOCoin/DIONS/releases) The official releases are Windows 10, Mac OSX High Sierra, and Debian Linux. The most current bootstrap files are also located at the wallet link above.</p>
We're hoping the guides will help carry you through the installation processes. If there are troubleshooting questions, please visit our [Telegram Support Channel.](https://web.telegram.org/#/im?p=@iodigitalsupport) 

## Debian Linux (Headless Terminal)
These steps will help guide you through set up the headless daemon client for the Sirius version in Debian. Debian is officially supported by the project but other distros are not at this time. Community members may be able to help with other distros. Ubuntu 18.04 and Raspberry Pi Raspian Jessie (see separate guide) have been confirmed working by the community. Sudo privileges are required.

*Update your distro and install required dependencies*  

`sudo apt-get update && sudo apt-get upgrade && sudo apt-get install build-essential -y && sudo apt-get install libssl-dev -y && sudo apt-get install libdb++-dev -y && sudo apt-get install libboost-all-dev -y && sudo apt-get install libqrencode-dev -y && sudo apt-get install libminiupnpc-dev -y`  

`cd /home/USERNAME/Downloads` (use your own username)

`sudo wget https://github.com/IOCoin/DIONS/releases/download/DIONS-SIRIUS-v5.0.0.0-g2e0786a/dions-demon-sirius-deb-rl.sh`

`sudo chmod +x dions-demon-sirius-deb-rl.sh`

`sudo ./dions-demon-sirius-deb-rl.sh`

There will be a feedback message in the terminal stating the daemon was installed as sampled in the picture. Screenshots reference Ragnorok version but are similar for newer versions.

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap1.png)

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
ALWAYS INCLUDE `iocoind` IN FRONT OF COMMAND ex. `iocoind getinfo`

`iocoind &` - start the daemon as background process

`stop` - stop the daemon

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

`walletpassphrase <passphrase> <timeout> true` - unlocks wallet for the timeout seconds for staking

## Bootstrap Blockchain Files

[Bootstrap Video Walkthrough](https://www.youtube.com/watch?v=jcfGE7ve0Cg&t=)

Bootstrap files are available from the Wallet Releases as well. The files are labeled IOC-BOOTSTRAP.zip. Before using the bootstrap files or modifying any files, make sure you back up your wallet.dat file securely. To use the bootstrap files, simply close the wallet, stop the daemon, and unzip the files into your installation folder (examples above); overwriting when prompted. Restart the wallet and let the chain sync the rest of the way.