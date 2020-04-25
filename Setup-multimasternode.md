You need at least a vps with 2 gb ram and 40 gb of hdd

After creating the first masternode

cd

mkdir .needycoin1

cp -R .needycoin/* .needycoin1/

cd .needycoin1

rm wallet.dat

import in this folder the files needycoind and needycoin-cli and chmod +x

Edit config file:

enablezeromint=0

rpcuser=xxxxxxxx # change it

rpcpassword=xxxxx # change it

rpcallowip=127.0.0.1

server=1

daemon=1

logtimestamps=1

maxconnections=256

masternode=1

rpcport=8889 # if previous was 8888

masternodeaddr=yourmasternodeaddress:8888

bind=your masternodeip

masternodeprivkey=yourprivatekey # change it

listen=0

Now we can start the masternode

cd .needycoin1

./needycoind -datadir=/root/.needycoin1 -config=/root/.needycoin1/needycoin.conf

Stop masternde or others commands:

./needycoin-cli --datadir=/root/.needycoin1 --conf=/root/.needycoin1/needycoin.conf stop
