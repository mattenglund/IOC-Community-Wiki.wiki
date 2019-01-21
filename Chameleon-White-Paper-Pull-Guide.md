## Chameleon White Paper Download Guide

Guide for Windows 10 Chameleon Molecular Ledger white paper published January 19, 2019


To prove the document storage and publishing capabilities of the I/O Coin Blockchain, The I/O Digital Foundation published the Chameleon Molecular Ledger white paper in the I/O Coin Blockch$

In order to download the white paper, new users only need to download the latest version of the I/O Coin wallet, sync the blockchain, and input a quick download script. For the community me$

By default, the I/O Coin Blockchain daemon files are located here:
'C:Program Files (x86)\DIONS HTML5 Wallet'

Per the installation video, the I/O Coin Blockchain wallet files are located here:
'C:\Users\username\AppData\Roaming\IOCoin'

BEFORE MODIFYING ANY FILE OR RUNNING SCRIPTS, PLEASE CREATE TWO BACKUPS OF YOUR COMPLETE WALLET FILES FOLDER. THIS MEANS BACKUP THE ENTIRE IOCoin FOLDER AND KEEP IT IN A COUPLE SAFE PLACES.

This guide continues with two schenarios:

1. The I/O Coin wallet is a fresh install of the aurora version v5.0.0.0-g5729cf1 (still Sirius daemon)
2. The I/O Coin wallet existed with a previous version and has now needs to be updated to the aurora version v.5.0.0.0-g5729cf1 (still Sirius daemon)

To find out what version wallet you're running, open the wallet and press escape to bring up the console. Type 'getinfo'

---FRESH INSTALL OF THE AURORA WALLET VERSION 5.0.0.0-g5729cf1---

If your wallet is installed and synced fully with the blockchain (hover over the wireless symbol and confirm block count with the block explorer**LINK**), go ahead and press escape to bring$



iocoind --datadir=C:\Users\username\AppData\Roaming\IOCoin\ -xscan

ioget chameleonwp.io C:\Users\username\Downloads\chameleonwp.pdf
