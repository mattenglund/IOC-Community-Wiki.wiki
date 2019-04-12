This is the home of the Debian guide and placeholder for the DebianGUI VPS installation video

## Wallets and Guides
All I/O Coin wallet installation files can be found within the I/O Coin Github [Wallet Releases.](https://github.com/IOCoin/DIONS/releases) The official releases are Windows 10, Mac OSX Mojave, and Debian Linux. The most current bootstrap files are also located at the wallet link above.</p>
We're hoping the guides will help carry you through the installation processes. If there are troubleshooting questions, please visit our [Telegram Support Channel.](https://web.telegram.org/#/im?p=@iodigitalsupport) 

## Installation 
These steps will help guide you through set up the wallet for the Sirius version in Debian. Debian is officially supported by the project but other distros are not at this time. Community members may be able to help with other distros. Ubuntu 18.04 and Raspberry Pi Raspian Jessie (both headless: see headless guide) have been confirmed working by the community. Sudo privileges are required.

*Update your distro and install required dependencies*  

```bash
sudo apt-get update && sudo apt-get upgrade && sudo apt-get install build-essential -y && sudo apt-get install libssl-dev -y && sudo apt-get install libdb++-dev -y && sudo apt-get install libboost-all-dev -y && sudo apt-get install libqrencode-dev -y && sudo apt-get install libminiupnpc-dev -y
```  
*Change your directory to your Downloads folder.*
```bash
cd /home/USERNAME/Downloads
```  
*Download the wallet release script. Verify on github latest version.*
```bash
sudo wget https://github.com/IOCoin/DIONS/releases/download/DIONS-SIRIUS-v5.0.0.0-g5729cf1/dions-aurora-deb.sh`
```
*Grant the script read, write, execute permissions.*
```bash
sudo chmod +x dions-aurora-deb.sh
```
*Run the wallet script.*
```bash
sudo ./dions-aurora-deb.sh
```

There will be a feedback message in the terminal stating the daemon was installed as sampled in the picture. Screenshots reference Ragnorok version but are similar for newer versions.

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap1.png)

*Then run the daemon. Running the daemon will create the folder structures. Use the & at the end to run as a background process.*

```bash
iocoind &
```

You will be prompted to create an iocoin.conf file with rpcuser and rpcpassword as seen from the terminal feedback. 

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap2.png)

Create the iocoin.conf file using nano. Copy and paste the rpcuser and rpcpassword into the iocoin.conf file.

```bash
sudo nano /home/USERNAME/.iocoin/iocoin.conf
```
While in the nano text editor, input your user and password information. Please create a user and your own password. Also, input the supernode information as seen in the sample screenshot below. After we open the wallet for the first time and `encryptwallet` you can change your wallet password.
```bash
rpcuser=iocoinrpc  
rpcpassword=<yourownpassword>  

addnode=amer.supernode.iocoin.io  
addnode=emea.supernode.iocoin.io  
addnode=apac.supernode.iocoin.io  
```
![](https://github.com/mattenglund/IOC-Community-Wiki/blob/master/iocoinconf.PNG)

Sample folder structure after creating the iocoin.conf file.

![Wallet Folder Structure](https://github.com/mattenglund/wiki-testing/blob/master/debiancap3.png)

The iocoin.conf file has been created, go ahead and start the daemon again. 
```bash
iocoind &
```
Now that the daemon is running in the terminal as a background process, we can continue working in the same terminal window. At this time, the daemon is starting to sync the whole blockchain from the beginning. You can run the `top` command just to make sure iocoind is running. Press q to exit top.

## Debian Wallet Graphical User Interface (GUI)

At this point, you can choose to run the Debian wallet headless or use the traditional wallet graphical user interface. The graphical interface file is located in the `/opt/dions/` directory.

![Debian Opt Directory](https://github.com/mattenglund/wiki-testing/blob/master/debianopt.png)

*Run the wallet either through terminal or by double clicking on the file in the File Manager.*

Terminal Command:
```bash
./iocoin-html5-wallet-2.0.0-x86_64.AppImage
```
or

File Manager program navigation. Double click on the file called iocoin-html5-wallet-2.0.0-x86_64.AppImage
![Debian Click Wallet](https://github.com/mattenglund/wiki-testing/blob/master/debianfmgui.png)

When you open the wallet for the first time, click New/Import Wallet. Then navigate to the `.iocoin` directory. Directories beginning with a . are hidden directories within a linux environment. At the next screen, right click in the directory window and select "Show Hidden Files". Then just single left click (highlight) the .iocoin directory and press ok. For reference, file path is:
```bash
/home/username/.iocoin
```
Once you confirm the folder, the I/O Coin logo will pulse while the daemon and wallet get started. After it is ready, the wallet will open and it should start syncing and picking up connections immediately.

PLEASE LET THE WALLET SYNC COMPLETELY TO THE CURRENT BLOCK BEFORE TRANSFERRING COINS

![Debian GUI Wallet](https://github.com/mattenglund/wiki-testing/blob/master/debiangui.png)

## Bootstrap Blockchain Files

[Bootstrap Video Walkthrough](https://www.youtube.com/watch?v=jcfGE7ve0Cg&t=)

Bootstrap files are available from the Wallet Releases as well. The files are labeled IOC-BOOTSTRAP.zip. Before using the bootstrap files or modifying any files, make sure you back up your wallet.dat file securely. To use the bootstrap files, simply close the wallet, stop the daemon, and unzip the files into your installation folder (examples above); overwriting when prompted. Restart the wallet and let the chain sync the rest of the way.