## Raspberry Pi 3 (Headless Terminal)
The Raspberry Pi does not have an officially supported release from the core team. However, the v.1 compiled daemon can be downloaded [here.](https://github.com/mattenglund/IOC-Community-Wiki/releases/tag/RaspPi_Daemon_v.1) This guide assumes a fresh install of Raspbian Jessie (do not use Raspian Stretch) [(specifically 07-05-17 Raspian Jessie Lite)](http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2017-07-05/) and direct access to the Raspberry Pi via ssh connection or direct interaction via terminal. Raspberry Pi security settings are outside the scope of this guide.

*Begin by updating your raspberry pi and installing the required dependencies. This will take a ~15-20 minutes*  

`sudo apt-get update && sudo apt-get upgrade && sudo apt-get install build-essential -y && sudo apt-get install libssl-dev -y && sudo apt-get install libdb++-dev -y && sudo apt-get install libboost-all-dev -y && sudo apt-get install libqrencode-dev -y && sudo apt-get install libminiupnpc-dev -y && sudo apt-get install unzip -y`

Download the daemon at the link above with the following command. This will download the daemon zip file into your `/home/USERNAME` folder. Usually it is home/pi if you've not created a new user account on your pi.

`cd && sudo wget https://github.com/mattenglund/IOC-Community-Wiki/releases/download/RaspPi_Daemon_v.1/ioc_rasppi_daemon_sirius_v.1_10-15-18.zip`

Unzip the zip file by using  
`unzip ioc_rasppi_daemon_sirius_v.1_10-15-18.zip`

Now change the permissions of the iocoind daemon file  
`sudo chmod 777 iocoind`

Copy `iocoind` into your `usr/local/bin/` folder with  
`sudo cp iocoind /usr/local/bin/`

Now we are ready to run the daemon for the first time by typing `iocoind`. Running the daemon creates the ~/.iocoin folder. It is time to create/modify the iocoin.conf file. The verbiage and screenshots from here are for Debian but it is the same process and file structure from here.

