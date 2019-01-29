## Private Key Backup Guide

### Crypto Currency Advice

Dumping the private keys of a wallet is extremely important and should be a practice of any user within the crypto currency space. This advice isn't just for I/O Coin wallet users: it is for every single wallet the user administers his or herself. Please take an hour to familiarize yourself with this process to ensure your coins' safety. Never share your private keys with anyone. The I/O Coin team will never request your private keys so please don't get scammed!

### Getting Started

This guide begins under the assumption the user is using the [most recent wallet release](https://github.com/IOCoin/DIONS/releases), fully synced blockchain, and backed up complete wallet directory somewhere safe. The default wallet directory for Windows 10 is located in **`C:\Users\username\AppData\Roaming\IOCoin`** as previously shown in the [Windows 10 Wallet Installation Guide Video](https://www.youtube.com/watch?v=wctiHEhaMUI).  

Dumping the wallet private key is a process used within the wallet console, windows command prompt, or terminal. If the user is dumping the private key within the wallet, the daemon call, **`iocoind`**, is NOT needed. If running the commands within the command prompt or terminal, please use **`iocoind`** daemon call to start the commands below.