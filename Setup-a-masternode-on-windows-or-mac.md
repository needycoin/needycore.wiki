Static public IP and open Firewall ports are essential to run a masternode!

Run the needycoin wallet and let it fully sync.

Go to Tools -> Debug Console.

In the Console window enter getaccountaddress MN and copy the result.

This is your masternode DEPOSIT ADDRESS, where with windows wallet only you will deposit 50,000 NED coins to create a masternode .

In the Console Debug window enter masternode genkey - this is your masternode privkey.

Go to Tools -> Open Wallet Configuration File. Open the file in Notepad. Then paste in the following lines.

masternode=1

masternodeprivkey=(masternode PRIVKEY)

externalip=(yourpublicIP)

Now save and close the file.

In the Console Debug window enter masternode outputs these are your masternode OUTPUT txhash and outputidx.

Go to Tools -> Open masternode Configuration File. Open the file in Notepad. Then paste:

masternodename yourpublicip:8888 yourprivatekeygenerated earlier txhash outputidx and replace masternodename, yourpublicip, yourprivatekeygeneratedearlier, txhash and outputidx.

It should look like:

PN 40.214.115.106:8888 88TqnWpr53JfkxubvZtQZNkFVWpZ5KHewHNtXzQNwh1pzMpt84t 31e9733f33cc1e370957a6845bf013bd016c896907a9d6f7b97ee32c072ca182 0 .

Now save and close the file.

Restart wallet.

Go to masternodes tab, select masternode named PN and press Start.

You should see the response:

Alias: PN

Successfully started masternode

Congratulations, your masternode is now running.

All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.
