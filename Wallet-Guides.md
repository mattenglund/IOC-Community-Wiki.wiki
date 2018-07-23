## Wallets and Guides
All I/O Coin wallet installation files can be found within the I/O Coin Github [Wallet Releases.](https://github.com/IOCoin/DIONS/releases) The official releases are Windows 10, Mac OSX Sierra, and Debian Linux. The most current bootstrap files are also located at the wallet link above.</p>
We're hoping the following guides will help carry you through the installation processes. If there are troubleshooting questions, please visit our [Telegram Support Channel.](https://web.telegram.org/#/im?p=@iodigitalsupport) 

## Windows 10
Please reference the github Wallet Releases link above. The Windows 10 wallet file ends with .exe. Download and install the wallet as prompted with the install menus. Below is an example of the default wallet installation folder and file structure. (Username is blacked out)
![](https://github.com/mattenglund/wiki-testing/blob/master/windowsinstallfolder.png)

The default folder for the daemon (iocoind.exe) is `C:\Program Files (x86)\DIONS HTML5 Wallet`

When using the wallet for the first time, please allow the wallet to pick up connections and sync the blockchain completely before trying to send coins to the wallet. This process can take days to sync the blockchain since it is over four years of history. If your wallet does not pick up connections, please see the section below to add nodes manually to the iocoin.conf file.</p> 

## Mac OSX Sierra ++Work in Progress++
Coming soon

## Debian Linux (Headless Terminal)
These steps will help guide you through set up the headless daemon client for the Ragnorok version in Debian. Debian is officially supported by the project but other distros are not at this time. Community members may be able to help with other distros. Sudo privileges are required.

`cd /home/user/Downloads`

`wget https://github.com/IOCoin/DIONS/releases/download/DIONS-SIRIUS-v5.0.0.0-g2e0786a/dions-demon-sirius-deb.sh`

`chmod +x dions-daemon-sirius-deb.sh`

`sudo ./dions-sirius-deb.sh`

There will be a feedback message in the terminal stating the daemon was installed as sampled in the picture. Screenshots reference Ragnorok version but are similar for newer versions.

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap1.png)

Then run the daemon. Running the daemon will create the folder structures.

`iocoind`

You will be prompted to create an iocoin.conf file with rpcuser and rpcpassword as seen from the terminal feedback. 

![](https://github.com/mattenglund/wiki-testing/blob/master/debiancap2.png)

Create the iocoin.conf file using nano. Copy and paste the rpcuser and rpcpassword into the iocoin.conf file.

`nano /home/USERNAME/.iocoin/iocoin.conf`

Sample folder structure after creating the iocoin.conf file.

![Wallet Folder Structure](https://github.com/mattenglund/wiki-testing/blob/master/debiancap3.png)

Now that the iocoin.conf file has been created, go ahead and start the daemon again with `iocoind`. Wait a couple minutes and then close the terminal window and reopen a different terminal window. We will check for connections and block count with the following command.

`iocoind getinfo`

Depending on the terminal feedback, there may or may not be connections. If there are connections and blocks, your blockchain file is syncing and we need to wait for it to fully sync before further use. If you are not picking up connections or blocks, we need to add nodes to the iocoin.conf file. See the Adding Nodes section at the bottom of this page. Also, if you want to use the blockchain bootstrap files to sync, you may use those files at this time. Just be sure to stop the daemon before making any changes to files.

Useful Commands:

Start the daemon - `iocoind`

Stop the daemon - `iocoind stop`

Getinfo - `iocoind getinfo`



## Raspberry Pi 3 (Headless community supported) ++Work in Progress++
Raspberry Pi is not an official release but does work with the help of the community. Coming soon

## Bootstrap Blockchain Files
Bootstrap files are available from the Wallet Releases as well. The files are labeled IOC-BOOTSTRAP.zip. Before using the bootstrap files or modifying any files, make sure you back up your wallet.dat file securely. To use the bootstrap files, simply close the wallet, stop the daemon, and unzip the files into your installation folder (examples above); overwriting when prompted. Restart the wallet and let the chain sync the rest of the way.

## Adding Nodes
If your wallet does not pick up connections after initial install, please close your wallet and stop the daemon. Then manually add nodes to your iocoin.conf file. The iocoin.conf file should be opened in a text editor (notepad, nano, etc.) and the complete node list pasted below your rpcuser and rpcpassword lines. The nodes list is located by clicking on the top node list button at the [block explorer.](https://chainz.cryptoid.info/ioc/#!network) 

![](https://github.com/mattenglund/wiki-testing/blob/master/nodes.png)

After you've saved the changes in your iocoin.conf file, close the file and open the I/O Coin wallet. The wallet should start picking up connections and syncing the blockchain.

## Upgrading from Protocol 60021 to 60022
*Working on compiling information to make the script update easy. This is a one-time script wallet update coming from the Orange version of the wallet to Cochise and beyond. At the time of this wiki entry, Sirius is the most recent wallet and it is protocol version 60022.* More to come soon