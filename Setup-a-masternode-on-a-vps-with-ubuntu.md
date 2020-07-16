This guide is for a single masternode, on a Ubuntu 16.04 64bit server (VPS) running headless and will be controlled from the wallet on your local computer (Control wallet). The wallet on the the VPS will be referred to as the Remote wallet. You will need your server details for progressing through this guide.

First the basic requirements:

    50,000 NED for masternode
    A main computer (Your everyday computer) – This will run the control wallet, hold your collateral 50,000 NED and can be turned on and off without affecting the masternode.
    Masternode Server (VPS – The computer that will be on 24/7)
    A unique IP address for your VPS / Remote wallet

(For security reasons, you’re are going to need a different IP for each masternode you plan to host) The basic reasoning for these requirements is that, you get to keep your NED in your local wallet and host your masternode remotely, securely.

Configuration:

    Using the control wallet, enter the debug console (Tools > Debug console) and type the following command: masternode genkey (This will be the masternode’s privkey. We’ll use this later…)
    Using the control wallet still, enter the following command: getaccountaddress chooseAnyNameForYourMasternode
    Now only from your Windows wallet send collateral to your address,will be generated masternode outputs (This gets the proof of transaction of sending 50,000 NED)
    Still on the main computer, go into the Needycoin data directory, by default in Windows it’ll be %Appdata%/needycoin or Linux (Ubuntu) ~/.needycoin

Find masternode.conf and add the following line to it:

<Name of Masternode(Use the name you entered earlier for simplicity)> :8888<The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>

Example: MN1 31.14.135.27:8888 892WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh c8f4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1

Substitute it with your own values and without the “<>”s

VPS Remote wallet install

    Log in to your VPS console as root or sudo user and copy paste lines:

cd ~ && sudo apt-get update && sudo apt-get install unzip nano build-essential libtool bsdmainutils autotools-dev autoconf pkg-config automake python3 libssl-dev libgmp-dev libzmq3-dev libevent-dev libboost-all-dev software-properties-common -y && sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libevent-2.0-5 libevent-pthreads-2.0-5 libevent-dev -y && wget https://github.com/needycoin/needycore/releases/download/1.0.0.0/needycoin.ubuntu16.04.zip && unzip needycoin.ubuntu16.04.zip && mkdir .needycoin

Configuration Cont.

nano ~/.needycoin/needycoin.conf

Make the config look like this:

rpcuser=longrandomusername

rpcpassword=longerrandompassword

rpcallowip=127.0.0.1

server=1

daemon=1

logtimestamps=1

maxconnections=256

masternode=1

masternodeprivkey=Result of Step 1

Make sure to replace rpcuser and rpcpassword with your own.

to exit the editor press Ctrl+o, enter and Ctrl+x

Start your Masternode:

Now, you need to finally start these things in this order – Start the daemon client in the VPS:

cd ~ && ./needycoin/./needycoind -daemon

Now, restart Control wallet (local wallet), go to needynode tab, select needynode and press "Start alias"

The following should appear: “Alias: “ “Successfully started Masternode”,

– Back in the VPS (remote wallet) and check Masternode status

./needycoin/./needycoin-cli masternode status

You should see something like:

{

“txhash” : “334545645643534534324238908f36ff4456454dfffff51311”,

“outputidx” : 0,

“netaddr” : “45.11.111.111:15110”,

“addr” : “B6fujc45645645445645R7TiCwexx1LA1”,

“status” : 4,

“message” : “masternode successfully started”

}

Congratulations! You have successfully created your masternode!

-------------------------------------
You can create a service for automatic startup of daemon
-----------------------------------------
sudo nano /etc/systemd/system/needycoin.service

* [Unit]
* Description=NED_MN
* After=network.target

* [Service]
* User=needycoin
* ExecStart=/home/needycoin/bin/needycoind -daemon -datadir=/home/needycoin/.needycoin -conf=/home/needycoin/.needycoin/needycoin.conf
* ExecStop=/home/needycoin/bin/needycoin-cli -datadir=/home/needycoin/.needycoin -conf=/home/needycoin/.needycoin/needycoin.conf stop
* TimeoutSec=10min
* Type=forking
* Restart=on-failure

* PrivateTmp=true
* ProtectSystem=full
* NoNewPrivileges=true
* PrivateDevices=true

* [Install]
* WantedBy=default.target

Press Ctrl + X to close the editor and Y and Enter to save the file.

systemctl enable needycoin
systemctl start needycoin

/home/needycoin/bin/needycoin-cli mnsync status