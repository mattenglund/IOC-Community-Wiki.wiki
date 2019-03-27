## Wallets and Guides
All I/O Coin wallet installation files can be found within the I/O Coin Github [Wallet Releases.](https://github.com/IOCoin/DIONS/releases) The official releases are Windows 10, Mac OSX High Sierra, and Debian Linux. The most current bootstrap files are also located at the wallet link above.</p>
We're hoping the guides will help carry you through the installation processes. If there are troubleshooting questions, please visit our [Telegram Support Channel.](https://web.telegram.org/#/im?p=@iodigitalsupport) 

[Installation Video Walkthrough](https://www.youtube.com/watch?v=wctiHEhaMUI&t=)

Please reference the github Wallet Releases link above and the video walkthrough if needed. The Windows 10 wallet file ends with .exe. Download and install the wallet as prompted with the install menus. Below is an example of the default wallet installation folder and file structure. (Username is blacked out)
![](https://github.com/mattenglund/wiki-testing/blob/master/windowsinstallfolder.png)

The default folder for the daemon (iocoind.exe) is:  

**`C:\Program Files (x86)\DIONS HTML5 Wallet`**

The default folder for the wallet files is:  

**`C:\Users\username\AppData\Roaming\IOCoin`**  

When using the wallet for the first time, please allow the wallet to pick up connections and sync the blockchain completely before trying to send coins to the wallet. This process can take days to sync the blockchain since it is over four years of history. </p>  

## Bootstrap Blockchain Files

[Bootstrap Video Walkthrough](https://www.youtube.com/watch?v=jcfGE7ve0Cg&t=)

Bootstrap files are available from the Wallet Releases as well. The files are labeled IOC-BOOTSTRAP.zip. Before using the bootstrap files or modifying any files, make sure you back up your wallet.dat file securely. To use the bootstrap files, simply close the wallet, stop the daemon, and unzip the files into your installation folder (examples above); overwriting when prompted. Restart the wallet and let the chain sync the rest of the way.