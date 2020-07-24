**Mining ELECTRON tokens with Proof of Work**

PoS and PoW are network algorithms and associated processes of coin minting including blockchain communications that ALL node operators of whatever sort must agree and adhere to for continued participation on the network. ION switched to the X11 algorithm at block 1760000 when the fork happened and version 5.0.0 of ION core was the protocol to follow.

With the rebase to DASH as well as added improvements from other codebases, the ION network that was before a pure PoS system (after the initial PoW stage early in the blockchain), the system is now PoW/PoS hybrid which adds many improvements to the ION blockchain and network including added speed, enhanced security and anonymity.*

***PoS (Proof of Stake = software mining):** An action and process of generating rewards by locking coins within a local wallet for Staking or through ION Masternode rewards that help to secure the network gain rewards (income)

***PoW = (Proof of Work = hardware mining):** An action block and process of generating rewards by solving blockhashes which are complex mathematical problems, if a miner with their mining hardware solves the particular blockheight with is a totally unique hash to any other on the network, they win the block reward. 

_ION coin blocks are ever moving along and climbing in number one by one, they are set at an incremental time to progress on to the next block with the previous block being full of network transactions - once the blockhash is solved, the transactions within can start the confirmation process and then the next blocks transactions will be pooled and ready for the next miner to submit their hashes and win the block reward._

Now you have read some info and background about PoW and PoS systems and mining you may be wanting to get mining ELEC tokens on the ION blockchain :)

**Mining with the computers CPU on the IONCORE QT wallet:**

Download the latest release from [https://github.com/ionomy/ion/releases](https://github.com/ionomy/ion/releases), install and let sync fully which is indicated by a green checkmark, you can also see the progress as the wallet is synchronising.

Once fully synced, open the ‘Debug Window’ from the File menu and type:

`setgenerate true -1`

After pressing return the wallet will start PoW mining and nothing more is needed than to wait and receive a reward but due to solo mining, this is not guaranteed. 

_Any sort of mining is a lottery, if you don’t take part there is no chance of a reward, if you do take part, you are taking part of a race with other miners and their hardware. No guarantee of a reward can be made, it is all about chance and one single hash, whatever the size of your mining machine or an entire mining farm._

**More info**

setgenerate generate ( genproclimit )

Set 'generate' true or false to turn generation on or off.
Generation is limited to 'genproclimit' processors, -1 is unlimited.
See the getgenerate call for the current setting.

**Arguments:**
1. generate         (boolean, required) Set to true to turn on generation, off to turn off.
2. genproclimit     (numeric, optional) Set the processor limit for when generation is on. Can be -1 for unlimited.

**Examples:**

Set the generation on with a limit of one processor
> ion-cli setgenerate true 1

**Check the setting**
> ion-cli getgenerate 

**Turn off generation**
> ion-cli setgenerate false

**Using json rpc**
> curl --user myusername --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "setgenerate", "params": [true, 1] }' -H 'content-type: text/plain;' http://127.0.0.1:52705/

**Mining with a CPU/GPU**

It is possible and in fact, will be required to mine with a suitable computers graphics card as more miners with their mining hardware join the ION network, difficulty also rises making it harder to solve the blocks as the blockchain progresses.

Download the latest release from [https://github.com/ionomy/ion/releases](https://github.com/ionomy/ion/releases), install and let synced fully which is indicated by a green checkmark, you can also see the progress as the wallet is synchronising.

Once fully synced, open the ioncoin.conf (wallet configuration file) file menu and populate the following, one command per line.

`rpcbind=192.168.1.14:3008`<br>
`rpcallowip=192.168.1.14`<br>
`rpcport=3009`<br>
`rpcauthr=ch4ng3.th15`<br>
`rpcpassword=m4ke.di553r3nt`<br>
`server=1`<br>
`daemon=1`<br>


Change the **rpcauth** and **rpcpassword** credentials to your own.

Find out your network IP address with ipconfig from the command line, network settings on the computer or with a network scanner changing the details on **rpcbind** and well as the port number (after:)

Change the **rpcbind** IP address to that of your machine as above.

Change **rpcallowip** to the value displayed in ipconfig.

Now save the ioncoin.conf and restart the computer.

Open the mining software and change to your own details using the following as an example, some switches and syntax entry could co different but just changing the details will work for your rig setup:

`./cpuminer -a x11 -o http://192.168.1.14:3008 -u rpc.auth -p 1234567890 -no-longpoll -no-getwork -no-stratum --coinbase-addr=iWdjBjXjtTHiKSNnQF2ooXjoKpVNAFg3Wn `

![cmd](https://ionomy.wiki/images/commandlinew.png)

Save the batch file or document, mining software and so on and run it.

You can run the above example after changing it from a command console or mining executable after setting the arguments.

**Switches**

-a is the algorithm ION utilises<br>
-o is the IP address of the QT wallet host computer<br>
-u change this to your rpcauth details, the same as entered in ioncoin.conf<br>
-p change this so it matches that entered in ioncoin.conf<br>
--coinbase-addr is optional and required in some cases<br>


**Stratum (connection)**

The above setup assumes you have a local stratum server set up, there are many different options available but operate the same-ish, just enter the details into it and run the mining command or batch file.

![stratum_mining](https://ionomy.wiki/images/stratum.png)

If you are connecting to a mining pool, copy the values that you are provided into the mining software and run.

**WARNING:**

Any sort of hardware mining can be expensive with the equipment used as well as risky with hardware failure/price volatility. The system running the commands will have extended periods of constant full use and utilisation that does shorten the life of components, make sure adequate cooling of the devices ‘mining’ and local electrical safety practices are fully adhered to!!!

No responsibility will be accepted for loss of any potential funds including hardware failure - anything you do with mining or the situations it may create is entirely your responsibility.

**Have fun ELEC mining!**






