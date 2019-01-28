## Private Key Backup Guide

This guide begins under the assumption the user using the most recent wallet release, fully synced blockchain, and backed up complete wallet directory somewhere safe. The default wallet directory for Windows 10 is located in `C:\Users\username\AppData\Roaming\IOCoin` as previously shown in the [Windows 10 Wallet Installation Guide Video](https://www.youtube.com/watch?v=wctiHEhaMUI).  

Dumping the wallet private key is a process used within the wallet console, windows command prompt, or terminal. If the user is dumping the private key within the wallet, the daemon call, `iocoind`, is NOT needed. If running the commands within the command prompt or terminal, please use `iocoind` daemon call to start the commands below.