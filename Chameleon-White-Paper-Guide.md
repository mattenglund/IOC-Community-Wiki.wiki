## Chameleon White Paper Download Guide

### Windows 10 Chameleon Molecular Ledger white paper published January 19, 2019

To prove the document storage and publishing capabilities of the I/O Coin Blockchain, The I/O Digital Foundation published the Chameleon Molecular Ledger white paper in the I/O Coin Blockchain. The white paper could have easily been published on the iocoin.io or iodigital.io websites but that doesn't prove working technology. Everyone with a synced I/O Coin wallet can choose to download the white paper from the chameleonwp.io DIONS (Decentralized Input Output Name Server). It is an alias controlled by the I/O Digital Foundation.

In order to pull the white paper, new users only need to download the latest version of the I/O Coin wallet, sync the blockchain, and input a quick download script. For the community members upgrading their existing wallets from a previous version, please follow and understand this comprehensive guide. Since DIONS names need to be synced as well as the blockchain, there is an additional script that needs to be custom modified for your local individual file paths on your computer. By file paths, those are the:  
1. Wallet daemon file path (iocoind)  
2. Wallet files path themselves (wallet.dat)  

Sample file paths are explained in detail in the Windows 10 Installation Video linked [here](https://www.youtube.com/watch?v=wctiHEhaMUI&t=). The video is for a prior version of the wallet so make sure you download the latest wallet version from the I/O Coin Github [here](https://github.com/IOCoin/DIONS/releases).

### Default File Paths
By default, the I/O Coin Blockchain daemon files are located here:  
`C:Program Files (x86)\DIONS HTML5 Wallet`

Per the installation video, the I/O Coin Blockchain wallet files are located here:  
`C:\Users\username\AppData\Roaming\IOCoin`

BEFORE MODIFYING ANY FILE OR RUNNING SCRIPTS, PLEASE CREATE A BACKUP OF YOUR COMPLETE WALLET FILES FOLDER. THIS MEANS BACKUP THE ENTIRE FOLDER AND KEEP IT IN A SAFE PLACE. IT IS ALSO A GOOD PRACTICE TO DUMP THE PRIVATE KEYS AND KEEP THEM IN A SAFE SPOT. PRIVATE KEYS GUIDE IS FORTHCOMING SOON.

### Script Steps
This guide is broken down into two sections:

1. The I/O Coin wallet is a fresh install of the aurora version v5.0.0.0-g5729cf1
2. The I/O Coin wallet existed with a previous version and now needs to be updated to the aurora version v.5.0.0.0-g5729cf1

To find out what version wallet you're running, open the wallet and press escape to bring up the console. Type `getinfo`. The wallet will still display Sirius because that is still the daemon version. Just be aware.

---FRESH INSTALL OF THE AURORA WALLET VERSION 5.0.0.0-g5729cf1---

If your wallet is installed and synced fully with the blockchain (hover over the wireless symbol and confirm block count with the block explorer**LINK**), go ahead and press escape to bring up the console. This console is very useful for displaying general wallet information as well as dumping/importing private keys.



iocoind --datadir=C:\Users\username\AppData\Roaming\IOCoin\ -xscan

ioget chameleonwp.io C:\Users\username\Downloads\chameleonwp.pdf
