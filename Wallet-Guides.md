## Wallets and Guides
All I/O Coin wallet installation files can be found within the I/O Coin Github [Wallet Releases.](https://github.com/IOCoin/DIONS/releases) The official releases are Windows 10, Mac OSX Sierra, and Debian Linux. The most current bootstrap files are also located at the wallet link above.</p>
We're hoping the following guides will help carry you through the installation processes. If there are troubleshooting questions, please visit our [Telegram Support Channel.](https://web.telegram.org/#/im?p=@iodigitalsupport) 

## Windows 10
Please reference the github Wallet Releases link above. The Windows 10 wallet file ends with .exe. Download and install the wallet as prompted with the install menus. Below is an example of the default wallet installation folder and file structure. (Username is blacked out)
![](https://github.com/mattenglund/wiki-testing/blob/master/windowsinstallfolder.png)

The default folder for the daemon (iocoind.exe) is `C:\Program Files (x86)\DIONS HTML5 Wallet`

When using the wallet for the first time, please allow the wallet to pick up connections and sync the blockchain completely before trying to send coins to the wallet. This process can take days to sync the blockchain since it is over four years of history. </p> 

## Debian Linux (Headless Terminal)
These steps will help guide you through set up the headless daemon client for the Sirius version in Debian. Debian is officially supported by the project but other distros are not at this time. Community members may be able to help with other distros. Sudo privileges are required.

`cd /home/user/Downloads`

`wget https://github.com/IOCoin/DIONS/releases/download/DIONS-SIRIUS-v5.0.0.0-g2e0786a/dions-demon-sirius-deb-rl.sh`

`chmod +x dions-demon-sirius-deb-rl.sh`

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

Now that the iocoin.conf file has been created, go ahead and start the daemon again with `iocoind`. Now that the daemon is running in the terminal window, reopen a different terminal window. We will work with this new terminal window to interact with the iocoind daemon.

## Useful Cli Commands  
ALWAYS INCLUDE `iocoind` IN FRONT OF COMMAND ex. `iocoind getinfo`

`iocoind` - start the daemon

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

Quick reference list of dependency packages  
`sudo apt-get install build-essential`  
`sudo apt-get install libssl-dev`  
`sudo apt-get install libdb++-dev`  
`sudo apt-get install libboost-all-dev`  
`sudo apt-get install libqrencode-dev`  
`sudo apt-get install libminiupnpc-dev`

## Raspberry Pi 3 (Headless Terminal)
The Raspberry Pi does not have an officially supported release from the core team. However, the v.1 compiled daemon can be downloaded [here.](https://github.com/mattenglund/IOC-Community-Wiki/releases/tag/RaspPi_Daemon_v.1) This guide assumes a fresh install of Raspbian Jessie (do not use Raspian Stretch) [(specifically 07-05-17 Raspian Jessie Lite)](http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2017-07-05/) and direct access to the Raspberry Pi via ssh connection or direct interaction via terminal. Raspberry Pi security settings are outside the scope of this guide.

Let's begin by downloading the daemon at the link above with the following command. This will download the daemon zip file into your `/home/username` folder. Usually it is home/pi if you've not created a new user account on your pi.

`cd && sudo wget https://github.com/mattenglund/IOC-Community-Wiki/releases/download/RaspPi_Daemon_v.1/ioc_rasppi_daemon_sirius_v.1_10-15-18.zip`

Unzip the zip file by using  
`unzip ioc_rasppi_daemon_sirius_v.1_10-15-18.zip`

Now change the permissions of the iocoind daemon file  
`sudo chmod 777 iocoind`

Copy `iocoind` into your `usr/local/bin/` folder with  
`sudo cp iocoind /usr/local/bin/`

Now we are ready to run the daemon for the first time by typing `iocoind &`. Please refer to the above Debian guide now as the process is the same. Running the daemon creates the ~/.iocoin folder, time to create/modify the iocoin.conf file 

## Bootstrap Blockchain Files
Bootstrap files are available from the Wallet Releases as well. The files are labeled IOC-BOOTSTRAP.zip. Before using the bootstrap files or modifying any files, make sure you back up your wallet.dat file securely. To use the bootstrap files, simply close the wallet, stop the daemon, and unzip the files into your installation folder (examples above); overwriting when prompted. Restart the wallet and let the chain sync the rest of the way.